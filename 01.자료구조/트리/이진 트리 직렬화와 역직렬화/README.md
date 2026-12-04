# 이진 트리 직렬화와 역직렬화

## 왜 직렬화가 필요한가

이진 트리는 노드들이 포인터로 이어진 <b>논리적인 구조</b>다. 포인터에 담긴 메모리 주소는 프로그램이 끝나거나 다른 컴퓨터로 가면 의미가 없어지므로, 트리를 파일이나 디스크에 저장하거나 네트워크로 보내려면 주소 없이도 다시 만들 수 있는 <b>물리적인 형태</b>(문자열, 바이트 열)로 바꿔야 한다. 이것을 <b>직렬화(serialization)</b>라고 하고, 그 문자열에서 원래 트리를 다시 만드는 것을 <b>역직렬화(deserialization)</b>라고 한다.

## 핵심: 빈 자리(null)까지 기록한다

순회 결과만 적으면 모양을 되살릴 수 없다. 예를 들어 전위 순회 결과가 `1, 2`라면 2가 1의 왼쪽 자식인지 오른쪽 자식인지 알 수 없다. 그래서 자식이 없는 자리를 `#` 같은 표시로 함께 적는다. null 표시를 넣으면 <b>전위 순회 한 번의 결과만으로</b> 트리를 하나로 정확히 복원할 수 있다.

```txt
    1
   / \
  2   3
     / \
    4   5

직렬화 결과 : 1,2,#,#,3,4,#,#,5,#,#
```

역직렬화는 이 문자열을 앞에서부터 하나씩 읽으며 같은 전위 순서로 노드를 만든다. 값이면 노드를 만들고 왼쪽·오른쪽을 차례로 재귀 생성하고, `#`이면 null을 돌려준다.

## 코드 (Java)

```java
import java.util.*;

class TreeNode {
    int val;
    TreeNode left, right;
    TreeNode(int val) { this.val = val; }
}

public class Codec {
    // 직렬화 : 전위 순회하며 값을 쓰고, null 자리는 "#"으로 쓴다
    public String serialize(TreeNode root) {
        StringBuilder sb = new StringBuilder();
        write(root, sb);
        return sb.toString();
    }

    private void write(TreeNode node, StringBuilder sb) {
        if (node == null) {
            sb.append("#,");
            return;
        }
        sb.append(node.val).append(',');
        write(node.left, sb);
        write(node.right, sb);
    }

    // 역직렬화 : 같은 전위 순서로 토큰을 하나씩 꺼내며 트리를 만든다
    public TreeNode deserialize(String data) {
        Deque<String> tokens = new ArrayDeque<>(Arrays.asList(data.split(",")));
        return read(tokens);
    }

    private TreeNode read(Deque<String> tokens) {
        String t = tokens.poll();
        if (t.equals("#")) return null;
        TreeNode node = new TreeNode(Integer.parseInt(t));
        node.left = read(tokens);
        node.right = read(tokens);
        return node;
    }
}
```

직렬화와 역직렬화 모두 노드와 null 자리를 한 번씩만 보므로 시간·공간 복잡도는 $O(n)$이다.

## 다른 방식과 주의할 점

- <b>레벨 순서(BFS) 직렬화</b> : 위에서부터 한 층씩 값을 적고 빈 자리는 null로 적는다. LeetCode가 트리를 `[1,2,3,null,null,4,5]`처럼 표기하는 방식이 이것이다. 사람이 읽기에는 이쪽이 더 직관적이다.
- <b>완전 이진 트리</b>라면 빈 자리가 생기지 않으므로 배열 표현을 그대로 적기만 해도 된다 (힙을 저장할 때).
- 재귀 방식은 편향 트리에서 재귀 깊이가 노드 수만큼 깊어져 Java에서 `StackOverflowError`가 날 수 있다. 노드가 아주 많다면 스택이나 큐를 쓰는 반복문 버전으로 바꾼다.
- 값 자체에 구분자(`,`)나 null 표시(`#`)가 들어갈 수 있는 경우(문자열 노드 등)에는 이스케이프 규칙을 정하거나 길이를 앞에 붙이는 방식으로 구분해야 한다.
