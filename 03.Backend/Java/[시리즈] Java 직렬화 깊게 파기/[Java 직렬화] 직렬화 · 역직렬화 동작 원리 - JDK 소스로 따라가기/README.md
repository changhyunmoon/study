# [Java 직렬화] 직렬화 · 역직렬화 동작 원리: JDK 소스로 따라가기

## 1. 언제 직렬화 · 역직렬화가 동작하나

이 글의 코드는 JDK 8의 `java.io.ObjectOutputStream` · `ObjectInputStream` · `ObjectStreamClass` 소스를 기준으로 한다.

`implements Serializable`을 붙였다고 저절로 직렬화되지는 않는다.<br>
Serializable은 메서드가 없는 표시용 인터페이스라서 붙이기만 하면 아무 일도 일어나지 않는다.

<b>누군가 </b><b>`ObjectOutputStream.writeObject()`</b><b>를 호출할 때 직렬화가, </b><b>`ObjectInputStream.readObject()`</b><b>를 호출할 때 역직렬화가 일어난다.</b> 내가 직접 호출하지 않아도 프레임워크가 안에서 호출하는 경우가 많다.

| 상황 | 직렬화 시점 | 역직렬화 시점 |
| --- | --- | --- |
| 직접 호출 (파일 · 소켓 · 바이트 배열) | `writeObject(obj)` 호출 | `readObject()` 호출 |
| 깊은 복사 (`SerializationUtils.clone` 등) | 메모리 바이트 배열에 씀 | 바로 다시 읽어 새 객체 생성 |
| Tomcat 세션 저장 (standalone Tomcat 기본 `StandardManager`) | 서버 종료 · 재배포 시 세션 전체를 `SESSIONS.ser` 파일로 저장 | 서버 시작 시 파일을 읽어 세션 복원 |
| 세션 클러스터링, Spring Session + Redis (기본 JDK 직렬화) | 세션을 저장할 때마다 | 요청에서 세션을 꺼낼 때 |
| Spring Cache + Redis 기본 설정 | `@Cacheable` 결과를 캐시에 넣을 때 | 캐시에서 꺼낼 때 |
| RMI 같은 원격 호출 | 인자 · 반환값을 보낼 때 | 받을 때 |

반대로 Jackson으로 JSON을 주고받는 REST 통신은 Java 직렬화가 아니다.<br>
Jackson은 Serializable을 보지 않고 getter · setter · 기본 생성자를 쓴다.

## 2. 실험: 예제 클래스

소스를 따라가기 전에, 동작을 눈으로 확인할 수 있는 작은 실험부터 해 본다.

```java
static class Person implements Serializable {
    private static final long serialVersionUID = 1L;
    private String name = "kim";
    private int age = 30;
    private transient String password = "secret";
    Person() { System.out.println("Person 생성자 호출"); }
}

// 직렬화
ObjectOutputStream oos = new ObjectOutputStream(bos);
oos.writeObject(new Person());
// 역직렬화
Person p = (Person) new ObjectInputStream(new ByteArrayInputStream(bytes)).readObject();
System.out.println(p.name + " " + p.age + " " + p.password);
```

실제 실행 결과는 다음과 같다.

```txt
Person 생성자 호출                  ← new Person() 할 때 한 번만 찍힘. 역직렬화 때는 안 찍힘
AC ED 00 05 73 72 00 0B 44 65 6D 6F 24 50 65 72 73 6F 6E 00 00 00 00 00 00 00 01 02 00 02
49 00 03 61 67 65 4C 00 04 6E 61 6D 65 74 00 12 4C 6A 61 76 61 2F 6C 61 6E 67 2F 53 74 72
69 6E 67 3B 78 70 00 00 00 1E 74 00 03 6B 69 6D
kim 30 null                        ← password는 "secret"이 아니라 null
```

이 결과에서 두 가지를 기억하고 아래 코드를 따라가면 이유가 보인다.

1. 역직렬화할 때 생성자가 실행되지 않았다.
2. transient 필드는 초기값(`"secret"`)이 아니라 `null`이 되었다.

## 3. 직렬화 순서

### 전체 흐름

```txt
new ObjectOutputStream(out)
 └ writeStreamHeader()                     AC ED 00 05 기록
oos.writeObject(person)
 └ writeObject0(person)
    ├ handles.lookup(obj)                  이미 쓴 객체면 참조 번호만 쓰고 끝
    ├ ObjectStreamClass.lookup(cl)         클래스 분석 (클래스당 한 번, 캐시)
    ├ writeReplace() 있으면 대체 객체로 바꿈
    ├ String / 배열 / enum / Serializable 분기
    │   └ 아무것도 아니면 NotSerializableException
    └ writeOrdinaryObject
       ├ TC_OBJECT(0x73)
       ├ writeClassDesc                    클래스 이름, UID, 필드 목록 → 부모 클래스 설명
       ├ handles.assign(obj)               이 객체에 번호 부여
       └ writeSerialData                   부모 → 자식 순서
          ├ private writeObject() 있으면 그것을 호출
          └ 없으면 defaultWriteFields
             ├ 기본형 필드 값을 한꺼번에 기록
             └ 참조형 필드마다 writeObject0 재귀 호출
```

### 3-1. 스트림 헤더

```java
// ObjectOutputStream 생성자에서 호출
protected void writeStreamHeader() throws IOException {
    bout.writeShort(STREAM_MAGIC);    // 0xACED
    bout.writeShort(STREAM_VERSION);  // 5
}
```

`new ObjectOutputStream()`을 만드는 순간 `AC ED 00 05`가 먼저 기록된다.<br>
역직렬화 쪽은 이 4바이트가 맞지 않으면 `StreamCorruptedException`을 던진다.

### 3-2. writeObject0: 무엇을 쓸지 정하는 분기점

```java
private void writeObject0(Object obj, boolean unshared) throws IOException {
    ...
    // ① 이미 쓴 객체인가?
    if ((obj = subs.lookup(obj)) == null) {
        writeNull(); return;
    } else if (!unshared && (h = handles.lookup(obj)) != -1) {
        writeHandle(h); return;          // TC_REFERENCE + 번호만 기록
    }
    ...
    // ② 클래스 분석 + writeReplace 확인
    for (;;) {
        desc = ObjectStreamClass.lookup(cl, true);
        if (!desc.hasWriteReplaceMethod() ||
            (obj = desc.invokeWriteReplace(obj)) == null ||
            (repCl = obj.getClass()) == cl) {
            break;
        }
        cl = repCl;
    }
    ...
    // ③ 종류별 분기
    if (obj instanceof String) {
        writeString((String) obj, unshared);
    } else if (cl.isArray()) {
        writeArray(obj, desc, unshared);
    } else if (obj instanceof Enum) {
        writeEnum((Enum<?>) obj, desc, unshared);
    } else if (obj instanceof Serializable) {
        writeOrdinaryObject(obj, desc, unshared);
    } else {
        throw new NotSerializableException(cl.getName());
    }
}
```

- <b>①</b> `handles`는 "이 스트림에 이미 쓴 객체 → 번호" 표다. 같은 객체를 다시 만나면 내용 대신 `TC_REFERENCE`와 번호만 쓴다. 그래서 A→B→A 같은 순환 참조도 무한 루프 없이 끝난다. 두 필드가 같은 객체를 가리키던 관계도 복원 후에 그대로 유지된다.
- <b>②</b> `writeReplace()`가 있으면 원래 객체 대신 그 반환값을 직렬화한다. [[Java 직렬화] Serializable · serialVersionUID · 직렬화 프록시 패턴](https://app.notion.com/p/439c64b6af2781b59301df533035250c)에서 다룬 직렬화 프록시 패턴이 이 지점을 이용한다.
- <b>③</b> <b>Serializable 검사는 여기서 단 한 번, </b><b>`instanceof`</b><b>로만 한다.</b> String · 배열 · enum은 Serializable 검사 전에 따로 처리된다. 어디에도 해당하지 않으면 `NotSerializableException`이 난다. 이 검사는 컴파일 때가 아니라 <b>실행 중 실제 객체를 쓸 때</b> 일어난다.

### 3-3. ObjectStreamClass: 클래스 분석

`ObjectStreamClass.lookup(cl)`은 클래스마다 한 번 아래 생성자를 실행해 "직렬화 설명서"를 만들고 캐시한다.

```java
private ObjectStreamClass(final Class<?> cl) {
    name = cl.getName();
    serializable = Serializable.class.isAssignableFrom(cl);
    ...
    Class<?> superCl = cl.getSuperclass();
    superDesc = (superCl != null) ? lookup(superCl, false) : null;   // 부모 설명 (부모가 Serializable 아니면 null)

    if (serializable) {
        suid = getDeclaredSUID(cl);                 // 선언된 serialVersionUID (없으면 null → 나중에 자동 계산)
        fields = getSerialFields(cl);               // 직렬화할 필드 목록
        cons = getSerializableConstructor(cl);      // 역직렬화 때 쓸 생성자
        writeObjectMethod = getPrivateMethod(cl, "writeObject",
            new Class<?>[] { ObjectOutputStream.class }, Void.TYPE);
        readObjectMethod = getPrivateMethod(cl, "readObject",
            new Class<?>[] { ObjectInputStream.class }, Void.TYPE);
        writeReplaceMethod = getInheritableMethod(cl, "writeReplace", null, Object.class);
        readResolveMethod  = getInheritableMethod(cl, "readResolve",  null, Object.class);
    }
    ...
    if (cons == null) {
        deserializeEx = new ExceptionInfo(name, "no valid constructor");
    }
}
```

직렬화할 필드는 이렇게 고른다.

```java
private static ObjectStreamField[] getDefaultSerialFields(Class<?> cl) {
    Field[] clFields = cl.getDeclaredFields();            // 이 클래스에 선언된 필드만 (부모 필드 X)
    int mask = Modifier.STATIC | Modifier.TRANSIENT;
    for (...) {
        if ((clFields[i].getModifiers() & mask) == 0) {   // static, transient 제외
            list.add(new ObjectStreamField(clFields[i], false, true));
        }
    }
    ...
}
```

필드 순서는 `Arrays.sort(fields)`로 정렬하는데, 기준은 아래와 같다.

```java
// ObjectStreamField
public int compareTo(Object obj) {
    ...
    if (isPrim != other.isPrimitive()) {
        return isPrim ? -1 : 1;          // 기본형이 먼저
    }
    return name.compareTo(other.name);   // 그다음 이름순
}
```

정리하면 다음과 같다.

- <b>`static`</b><b>, </b><b>`transient`</b><b> 필드는 아예 목록에서 빠진다.</b> 그래서 바이트에 `password`가 없다.
- 필드 목록은 <b>클래스 단위</b>다. 부모 클래스 필드는 부모의 `ObjectStreamClass`가 따로 가진다.
- 필드는 <b>선언 순서가 아니라</b> "기본형 먼저, 그다음 이름순"으로 쓴다. 예제에서 `age`(int)가 `name`(String)보다 먼저 나온 이유다.
- `writeObject` · `readObject`는 인터페이스 메서드가 아니라 <b>이름과 시그니처로 찾는 private 메서드</b>다. 오타가 있거나 `private`이 아니면 조용히 무시된다.
- 생성자 `cons`를 이 시점에 미리 구해 둔다. 이 생성자가 역직렬화의 핵심인데, 4-4에서 설명한다.

### 3-4. writeOrdinaryObject + writeNonProxy: 클래스 설명 쓰기

```java
private void writeOrdinaryObject(Object obj, ObjectStreamClass desc, boolean unshared) {
    desc.checkSerialize();
    bout.writeByte(TC_OBJECT);           // 0x73
    writeClassDesc(desc, false);         // 클래스 설명
    handles.assign(unshared ? null : obj);   // 이 객체에 번호 부여
    if (desc.isExternalizable() && !desc.isProxy()) {
        writeExternalData((Externalizable) obj);
    } else {
        writeSerialData(obj, desc);      // 필드 값
    }
}
```

클래스 설명은 `writeNonProxyDesc` → `ObjectStreamClass.writeNonProxy`가 쓴다.

```java
void writeNonProxy(ObjectOutputStream out) throws IOException {
    out.writeUTF(name);                     // 클래스 이름
    out.writeLong(getSerialVersionUID());   // UID (선언 없으면 여기서 computeDefaultSUID)
    byte flags = 0;
    ...  flags |= SC_SERIALIZABLE;  if (hasWriteObjectData) flags |= SC_WRITE_METHOD;
    out.writeByte(flags);
    out.writeShort(fields.length);          // 필드 개수
    for (ObjectStreamField f : fields) {
        out.writeByte(f.getTypeCode());     // 'I', 'L' ...
        out.writeUTF(f.getName());
        if (!f.isPrimitive()) out.writeTypeString(f.getTypeString());  // "Ljava/lang/String;"
    }
}
```

`writeNonProxyDesc`는 이것을 쓴 뒤 `TC_ENDBLOCKDATA(0x78)`를 쓰고, `writeClassDesc(desc.getSuperDesc(), false)`로 <b>부모 클래스 설명을 이어서</b> 쓴다.<br>
부모가 Serializable이 아니면 superDesc가 null이라 `TC_NULL(0x70)`이 기록된다.

클래스 설명에도 handles 번호가 붙는다.<br>
그래서 같은 클래스 객체를 여러 개 쓰면 두 번째부터는 설명 대신 참조 번호만 쓴다.

### 3-5. writeSerialData: 부모부터 자식 순서로

```java
private void writeSerialData(Object obj, ObjectStreamClass desc) {
    ObjectStreamClass.ClassDataSlot[] slots = desc.getClassDataLayout();   // 가장 위 Serializable 부모 → 자기 자신
    for (int i = 0; i < slots.length; i++) {
        ObjectStreamClass slotDesc = slots[i].desc;
        if (slotDesc.hasWriteObjectMethod()) {
            ...
            slotDesc.invokeWriteObject(obj, this);   // 커스텀 private writeObject 호출
            ...
            bout.writeByte(TC_ENDBLOCKDATA);
        } else {
            defaultWriteFields(obj, slotDesc);       // 기본 방식
        }
    }
}
```

`getClassDataLayout`은 "Serializable이 아닌 첫 부모" 직전까지만 슬롯을 만든다.<br>
그래서 <b>Serializable이 아닌 부모 클래스의 필드는 저장되지 않는다.</b>

커스텀 `writeObject`는 클래스(슬롯)마다 따로 호출된다.<br>
그 안에서 부모 필드까지 쓸 필요는 없고, `defaultWriteObject()`로 자기 필드만 쓰면 된다.

### 3-6. defaultWriteFields: 값 쓰기

```java
private void defaultWriteFields(Object obj, ObjectStreamClass desc) {
    ...
    desc.getPrimFieldValues(obj, primVals);          // 기본형 필드 값을 바이트 배열로
    bout.write(primVals, 0, primDataSize, false);    // 한 번에 기록

    desc.getObjFieldValues(obj, objVals);            // 참조형 필드 값들
    for (int i = 0; i < objVals.length; i++) {
        writeObject0(objVals[i], fields[numPrimFields + i].isUnshared());   // 재귀!
    }
}
```

- 값은 <b>getter를 호출하지 않고</b> `FieldReflector`가 `Unsafe`로 필드 메모리 위치(offset)에서 직접 읽는다. getter에 로직이 있어도 실행되지 않는다.
- 참조형 필드는 <b>다시 </b><b>`writeObject0`</b><b>를 호출</b>한다. 객체 그래프를 깊이 우선으로 끝까지 따라간다. 그 길 어딘가에 Serializable이 아닌 객체가 하나라도 있으면 그 지점에서 `NotSerializableException`이 난다.

### 3-7. 결과 바이트 해석

이제 2장 실험에서 나온 바이트를 앞에서부터 해석할 수 있다.

| 바이트 | 의미 | 만든 코드 |
| --- | --- | --- |
| `AC ED 00 05` | 매직 넘버, 버전 | `writeStreamHeader` |
| `73` | TC\_OBJECT: 새 객체 시작 | `writeOrdinaryObject` |
| `72` | TC\_CLASSDESC: 클래스 설명 시작 | `writeNonProxyDesc` |
| `00 0B` `Demo$Person` | 클래스 이름 (11바이트) | `writeNonProxy` |
| `00 00 00 00 00 00 00 01` | serialVersionUID = 1 | `writeNonProxy` |
| `02` | 플래그 SC\_SERIALIZABLE | `writeNonProxy` |
| `00 02` | 필드 2개 (password 없음) | `writeNonProxy` |
| `49` `00 03` `age` | 'I'(int) age | `writeNonProxy` |
| `4C` `00 04` `name` `74 00 12 Ljava/lang/String;` | 'L'(객체) name, 타입 문자열 | `writeNonProxy` |
| `78` | TC\_ENDBLOCKDATA: 클래스 설명 끝 | `writeNonProxyDesc` |
| `70` | TC\_NULL: Serializable 부모 없음 | `writeClassDesc(superDesc)` |
| `00 00 00 1E` | age = 30 | `defaultWriteFields` (기본형) |
| `74 00 03 6B 69 6D` | TC\_STRING "kim" | `defaultWriteFields` → `writeObject0` → `writeString` |

클래스의 <b>코드(메서드)는 전혀 들어가지 않는다.</b> 클래스 이름과 필드 값만 들어간다.<br>
받는 쪽 JVM에 같은 클래스가 있어야 복원할 수 있는 이유다.

## 4. 역직렬화 순서

### 전체 흐름

```txt
new ObjectInputStream(in)
 └ readStreamHeader()                       AC ED 00 05 확인
ois.readObject()
 └ readObject0
    switch (첫 바이트)
     TC_NULL      → null
     TC_REFERENCE → handles에서 이미 만든 객체 반환
     TC_STRING    → 문자열
     TC_OBJECT    → readOrdinaryObject
        ├ readClassDesc → readNonProxyDesc
        │   ├ 스트림에서 클래스 설명 읽기
        │   ├ resolveClass                  클래스 이름으로 Class.forName
        │   ├ filterCheck                   역직렬화 필터 (설정했을 때만)
        │   └ initNonProxy                  UID 비교, 필드 이름 매칭
        ├ desc.newInstance()                ← 내 클래스 생성자를 부르지 않고 객체 생성
        ├ handles.assign(obj)
        ├ readSerialData                    부모 → 자식 순서
        │   ├ private readObject() 있으면 그것을 호출
        │   └ 없으면 defaultReadFields       필드에 값을 직접 넣음 (참조형은 readObject0 재귀)
        └ readResolve() 있으면 반환값으로 교체
 └ (최상위에서) 등록된 validation 콜백 실행
 └ 호출한 쪽에서 (Person) 캐스팅
```

### 4-1. readObject0: 첫 바이트로 분기

```java
private Object readObject0(Class<?> type, boolean unshared) throws IOException {
    ...
    byte tc = bin.peekByte();
    switch (tc) {
        case TC_NULL:       return readNull();
        case TC_REFERENCE:  return type.cast(readHandle(unshared));   // 이미 만든 객체
        case TC_STRING:
        case TC_LONGSTRING: return checkResolve(readString(unshared));
        case TC_ARRAY:      return checkResolve(readArray(unshared));
        case TC_ENUM:       return checkResolve(readEnum(unshared));
        case TC_OBJECT:     return checkResolve(readOrdinaryObject(unshared));
        ...
        default: throw new StreamCorruptedException(String.format("invalid type code: %02X", tc));
    }
}
```

직렬화 때 기록한 태그(`73`, `74`, `71` …)를 보고 그대로 되짚어 간다.<br>
<b>무엇을 만들지는 바이트가 결정한다.</b> 내가 `(Person)`으로 캐스팅하는 것은 `readObject()`가 모든 일을 끝내고 반환한 다음이다.

### 4-2. readNonProxyDesc + resolveClass: 클래스 찾기

```java
private ObjectStreamClass readNonProxyDesc(boolean unshared) throws IOException {
    ...
    readDesc = readClassDescriptor();          // 스트림의 클래스 이름, UID, 필드 목록
    ...
    cl = resolveClass(readDesc);               // 내 JVM에서 클래스 찾기
    ...
    filterCheck(cl, -1);                       // ObjectInputFilter (설정 시)
    ...
    desc.initNonProxy(readDesc, cl, resolveEx, readClassDesc(false));   // 부모 설명도 재귀로 읽음
    ...
}

protected Class<?> resolveClass(ObjectStreamClass desc) throws IOException, ClassNotFoundException {
    String name = desc.getName();
    return Class.forName(name, false, latestUserDefinedLoader());
}
```

<b>스트림에 적힌 이름 문자열로 클래스를 로드한다.</b> 클래스 이름이나 패키지를 바꾸면 예전 바이트를 읽을 때 `ClassNotFoundException`이 난다.<br>
또 바이트를 만든 사람이 원하는 클래스를 지정할 수 있다는 뜻이기도 하다(보안 문제, 5-9 참고).

### 4-3. initNonProxy: UID 비교와 필드 매칭

```java
void initNonProxy(ObjectStreamClass model, Class<?> cl, ...) throws InvalidClassException {
    long suid = Long.valueOf(model.getSerialVersionUID());   // 스트림의 UID
    ...
    osc = lookup(cl, true);                                  // 내 클래스 분석 결과
    if (model.serializable == osc.serializable &&
            !cl.isArray() &&
            suid != osc.getSerialVersionUID()) {
        throw new InvalidClassException(osc.name,
            "local class incompatible: " +
            "stream classdesc serialVersionUID = " + suid +
            ", local class serialVersionUID = " + osc.getSerialVersionUID());
    }
    ...
    fieldRefl = getReflector(fields, localDesc);   // 내부에서 matchFields 호출
}
```

`!cl.isArray()` 조건 때문에 배열 클래스는 UID가 달라도 예외가 나지 않는다.<br>
`matchFields`는 스트림의 필드와 내 클래스의 필드를 <b>이름으로</b> 짝짓는다.

- 이름이 같은데 타입이 다르면 → `InvalidClassException("incompatible types for field ...")`
- 스트림에만 있는 필드 → 값을 읽고 버린다.
- 내 클래스에만 있는 필드 → 스트림에 값이 없으니 손대지 않는다. 생성자도 안 돌기 때문에 <b>0 / false / null</b>로 남는다.

즉 UID만 같게 유지하면 필드 추가 · 삭제는 견디지만, 필드 타입 변경은 견디지 못한다.

### 4-4. 객체 생성: 생성자를 건너뛰는 원리

3-3에서 미리 구해 둔 생성자가 여기서 쓰인다.

```java
private static Constructor<?> getSerializableConstructor(Class<?> cl) {
    Class<?> initCl = cl;
    while (Serializable.class.isAssignableFrom(initCl)) {   // Serializable인 동안 계속 위로
        Class<?> prev = initCl;
        if ((initCl = initCl.getSuperclass()) == null || ... ) {
            return null;
        }
    }
    // 여기 도착한 initCl = "Serializable이 아닌 첫 부모" (보통 Object)
    Constructor<?> cons = initCl.getDeclaredConstructor((Class<?>[]) null);   // 그 부모의 기본 생성자
    if ((mods & Modifier.PRIVATE) != 0 || ...) {
        return null;                                        // private이면 사용 불가
    }
    cons = reflFactory.newConstructorForSerialization(cl, cons);
    ...
    return cons;
}
```

`newConstructorForSerialization(cl, cons)`는 "<b>타입은 Person, 실행하는 생성자 코드는 Object()</b>"인 특수 생성자를 만든다.<br>
그래서 다음과 같은 일이 일어난다.

- `Person()` 생성자 본문이 실행되지 않는다. 예제에서 "Person 생성자 호출"이 역직렬화 때 찍히지 않았다.
- 필드 초기값 코드(`= "kim"`, `= "secret"`)도 생성자 안으로 컴파일되기 때문에 함께 실행되지 않는다. 모든 필드가 0 / null인 빈 객체가 만들어진다.
- Serializable이 아닌 부모가 있으면 <b>그 부모의 기본 생성자는 실행</b>된다. 그 부모에 기본 생성자가 없거나 private이면 `null`이 반환되고, 역직렬화 때 `InvalidClassException: no valid constructor`가 난다.

### 4-5. readOrdinaryObject: 생성 → 번호 → 채우기 → 교체

```java
private Object readOrdinaryObject(boolean unshared) throws IOException {
    ...
    ObjectStreamClass desc = readClassDesc(false);       // 4-2, 4-3
    desc.checkDeserialize();
    ...
    obj = desc.isInstantiable() ? desc.newInstance() : null;   // 4-4: 빈 객체

    passHandle = handles.assign(unshared ? unsharedMarker : obj);   // 채우기 "전에" 번호 등록
    ...
    if (desc.isExternalizable()) {
        readExternalData((Externalizable) obj, desc);
    } else {
        readSerialData(obj, desc);                       // 4-6: 필드 채우기
    }
    handles.finish(passHandle);

    if (obj != null && ... && desc.hasReadResolveMethod()) {
        Object rep = desc.invokeReadResolve(obj);        // readResolve 결과로 교체
        ...
        handles.setObject(passHandle, obj = rep);
    }
    return obj;
}
```

`handles.assign`이 필드를 채우기 <b>전에</b> 실행된다는 점이 중요하다.<br>
순환 참조 때문에 필드 안에서 자기 자신을 다시 만나면 <b>아직 덜 채워진 객체</b>를 받는다(5-8 참고).

### 4-6. readSerialData + defaultReadFields: 필드 채우기

```java
private void readSerialData(Object obj, ObjectStreamClass desc) throws IOException {
    ObjectStreamClass.ClassDataSlot[] slots = desc.getClassDataLayout();   // 부모 → 자식
    for (int i = 0; i < slots.length; i++) {
        ObjectStreamClass slotDesc = slots[i].desc;
        if (slots[i].hasData) {
            if (slotDesc.hasReadObjectMethod()) {
                slotDesc.invokeReadObject(obj, this);    // 커스텀 private readObject
            } else {
                defaultReadFields(obj, slotDesc);
            }
            ...
        } else {
            // 스트림에 이 클래스 데이터가 없음 (그 뒤에 부모 클래스가 추가된 경우 등)
            if (obj != null && slotDesc.hasReadObjectNoDataMethod() ...) {
                slotDesc.invokeReadObjectNoData(obj);
            }
        }
    }
}

private void defaultReadFields(Object obj, ObjectStreamClass desc) throws IOException {
    ...
    bin.readFully(primVals, 0, primDataSize, false);
    if (obj != null) {
        desc.setPrimFieldValues(obj, primVals);          // 기본형: 메모리에 직접 쓰기
    }
    for (int i = 0; i < objVals.length; i++) {
        ObjectStreamField f = fields[numPrimFields + i];
        objVals[i] = readObject0(Object.class, f.isUnshared());   // 참조형: 재귀로 객체 만들기
        ...
    }
    if (obj != null) {
        desc.setObjFieldValues(obj, objVals);            // 내부에서 unsafe.putObject(obj, offset, val)
    }
}
```

- 값은 <b>setter를 거치지 않고</b> `Unsafe`로 필드 메모리에 직접 넣는다. setter의 검증 로직은 실행되지 않고, `final` 필드에도 값이 들어간다.
- 스트림에 없는 transient 필드는 아무도 건드리지 않아 4-4에서 만든 기본값(null) 그대로다. 예제 결과가 `kim 30 null`이 된 이유다.

## 5. 이런 특징 때문에 코딩할 때 주의할 점

지금까지 본 코드에서 실무에서 조심해야 할 점들이 그대로 나온다.<br>
항목마다 근거가 된 코드를 함께 적는다.

### 5-1. Serializable 검사는 실행 중에, 객체 그래프 전체에 대해 일어난다

근거: `writeObject0`의 `instanceof Serializable` + `defaultWriteFields`의 재귀

- 내 클래스에 Serializable을 붙여도 <b>필드로 가진 객체 중 하나라도</b> Serializable이 아니면 실패한다. 컴파일 오류가 아니라 실제로 직렬화할 때 `NotSerializableException`이 난다.
- 특히 놓치기 쉬운 것은 서비스 · Logger · Connection 같은 필드, 비 static 내부 클래스, 람다 · 익명 클래스다. 비 static 내부 클래스는 바깥 객체를 가리키는 숨은 필드 `this$0`가 있어서 바깥 객체까지 끌려간다.
- 저장할 필요 없는 것은 `transient`로 빼고, 내부 클래스는 `static`으로 만든다.
- 세션이나 캐시에 넣는 객체라면 지금 당장 문제가 없어도 Tomcat 재시작 · Redis 저장 시점에 터진다.

### 5-2. 역직렬화 때 생성자 · 필드 초기값이 실행되지 않는다

근거: `getSerializableConstructor`, `newConstructorForSerialization`

- `transient` 필드는 선언할 때 준 초기값이 아니라 0 / null이 된다. 다시 채워야 하면 `readObject` 안에서 `defaultReadObject()` 다음에 직접 초기화한다.
- 생성자에서 하던 검증(null 체크, 범위 체크)이 실행되지 않는다. 바이트를 조작하면 생성자로는 만들 수 없는 잘못된 상태의 객체가 생길 수 있다.
- 불변식이 중요한 클래스는 `readObject`에서 다시 검증하거나 직렬화 프록시 패턴([[Java 직렬화] Serializable · serialVersionUID · 직렬화 프록시 패턴](https://app.notion.com/p/439c64b6af2781b59301df533035250c))을 쓴다.

### 5-3. getter · setter를 거치지 않는다

근거: `FieldReflector`의 `Unsafe` 직접 접근

- getter에서 값을 가공하거나 setter에서 검증 · 변환하더라도 직렬화에는 반영되지 않는다. 저장되는 것은 필드에 들어 있는 원본 값이다.

### 5-4. serialVersionUID는 직접 선언한다

근거: `initNonProxy`의 UID 비교

- 선언하지 않으면 클래스 구조로 자동 계산된다. 메서드 하나 · 필드 하나만 바뀌어도 배포 후 예전 데이터(세션 파일, 캐시)를 읽을 때 `InvalidClassException`이 난다.
- 자동 계산 방식과 선언 규칙은 [[Java 직렬화] Serializable · serialVersionUID · 직렬화 프록시 패턴](https://app.notion.com/p/439c64b6af2781b59301df533035250c)에 정리했다.

### 5-5. 필드 타입은 바꾸지 말고, 추가 · 삭제만 한다

근거: `matchFields`

- 필드는 이름으로 짝지어지므로 추가 · 삭제는 견디지만, 타입 변경(예: `int` → `long`)은 `incompatible types for field`로 실패한다.
- 새로 추가한 필드는 예전 데이터를 읽으면 초기값이 아니라 0 / null이다. null이 들어와도 동작하게 짠다.
- 클래스 이름 · 패키지 이동도 `resolveClass`가 이름으로 찾기 때문에 깨진다.

### 5-6. Serializable이 아닌 부모 클래스의 필드는 저장되지 않는다

근거: `getClassDataLayout`, `getSerializableConstructor`

- 부모 필드는 저장되지 않고, 역직렬화 때 부모의 기본 생성자로만 초기화된다. 부모에 접근 가능한 기본 생성자가 없으면 `no valid constructor` 오류가 난다.
- 부모 상태도 저장해야 하면 부모를 Serializable로 만들거나, 자식의 `writeObject` · `readObject`에서 직접 쓰고 읽는다.

### 5-7. 같은 스트림에 같은 객체를 다시 쓰면 내용이 아니라 참조만 기록된다

근거: `writeObject0`의 `handles.lookup`

```java
oos.writeObject(person);      // 내용 기록
person.setAge(40);
oos.writeObject(person);      // 같은 객체 → 참조 번호만 기록. 읽으면 age는 여전히 30
```

- 소켓처럼 하나의 스트림을 오래 쓰면서 같은 객체를 반복해서 보내면 변경이 반영되지 않는다. `oos.reset()`으로 handles를 비우거나 `writeUnshared()`를 쓴다.
- handles 표가 쓴 객체를 계속 잡고 있어서, 오래 열어 둔 스트림은 메모리 누수의 원인이 되기도 한다.

### 5-8. 객체 그래프가 크거나 깊으면 느리고 위험하다

근거: `defaultWriteFields` / `defaultReadFields`의 재귀

- 참조를 따라 전부 딸려 가므로 의도보다 훨씬 많은 데이터가 저장될 수 있다.
- 연결 리스트처럼 깊게 이어진 구조는 재귀가 깊어져 `StackOverflowError`가 날 수 있다. JDK의 `LinkedList`가 `first` · `last`를 `transient`로 두고 커스텀 `writeObject`에서 원소만 차례로 쓰는 이유다. `ArrayList`도 내부 배열 `elementData`를 `transient`로 두고, 빈 칸을 빼고 `size`개만 쓴다.
- 순환 참조가 있으면 4-5처럼 덜 채워진 객체가 먼저 전달된다. 그래서 `readObject` 안에서 다른 필드 객체의 `hashCode()` · 메서드를 호출하는 코드는 조심해야 한다. HashSet · HashMap 원소가 아직 덜 복원된 상태일 수 있다.

### 5-9. 신뢰할 수 없는 바이트는 역직렬화하지 않는다

근거: `resolveClass`가 스트림의 이름으로 클래스를 로드하고, 캐스팅은 `readObject()`가 끝난 뒤에야 일어남

- 바이트를 만든 쪽이 어떤 클래스를 만들지 정한다. 클래스패스에 있는 아무 Serializable 클래스나 생성되고, 그 클래스의 `readObject` · `readResolve`가 실행된다.
- 이를 엮어 원격 코드 실행을 일으키는 공격(가젯 체인)이 실제로 많았다.
- 외부에서 받은 데이터는 JSON 같은 형식을 쓴다. 꼭 Java 직렬화를 써야 하면 `ObjectInputFilter`(`jdk.serialFilter`)로 허용할 클래스를 제한한다. 코드의 `filterCheck`가 그 지점이다.

### 5-10. 싱글턴은 readResolve가 필요하다

근거: `readOrdinaryObject`의 `newInstance`와 `invokeReadResolve`

- 역직렬화는 항상 새 객체를 만들기 때문에 싱글턴이 두 개가 된다. `readResolve()`에서 기존 인스턴스를 반환해야 한다.
- enum은 이름만 저장하고 `valueOf`로 찾아오기 때문에 따로 할 일이 없다.

### 5-11. 커스텀 writeObject · readObject는 정확한 시그니처로 쓰고, 순서를 맞춘다

근거: `getPrivateMethod(cl, "writeObject", ...)`, `invokeWriteObject` / `invokeReadObject`

- `private void writeObject(ObjectOutputStream)`, `private void readObject(ObjectInputStream)`이어야 한다. 이름 · 접근제어자 · 파라미터가 다르면 오류 없이 무시되고 기본 방식으로 동작한다.
- 맨 앞에서 `defaultWriteObject()` / `defaultReadObject()`를 부르고, 추가로 쓴 값은 <b>쓴 순서 그대로</b> 읽는다.

## 6. 한 줄 정리

직렬화는 <b>"클래스 이름 + UID + 필드 목록"을 쓰고, 필드 값을 메모리에서 직접 꺼내 참조를 따라가며 재귀로 기록</b>하는 것이다.<br>
역직렬화는 <b>바이트에 적힌 이름으로 클래스를 찾아 UID를 비교하고, 내 생성자를 건너뛴 빈 객체를 만든 뒤 필드에 값을 직접 넣는</b> 것이다.

주의할 점은 대부분 세 가지에서 나온다.

1. 생성자 · getter · setter를 거치지 않는다.
2. 그래프 전체를 재귀로 따라간다.
3. 이름과 UID로 클래스를 맞춘다.

<!-- series:start -->

---

이전 글: [[Java 직렬화] Serializable · serialVersionUID · 직렬화 프록시 패턴](../[Java%20직렬화]%20Serializable%20·%20serialVersionUID%20·%20직렬화%20프록시%20패턴/)

<!-- series:end -->
