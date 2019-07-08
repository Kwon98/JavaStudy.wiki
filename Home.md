## title
여기는 본문


* list1
* list2

> 여기는 인용문 입니다.

```
package study.CollectionsFramWork;

import java.util.HashSet;

import java.util.Iterator;

public class SetDemo {

	public static void main(String[] args) {
		// TODO Auto-generated method stub
		HashSet<Integer> A = new HashSet<Integer>();
		A.add(1);
		A.add(2);
		A.add(3);
		
		HashSet<Integer> B = new HashSet<Integer>();
		B.add(3);
		B.add(4);
		B.add(5);
		
		HashSet<Integer> C = new HashSet<Integer>();
		C.add(1);
		C.add(2);
		
		System.out.println(A.containsAll(B)); //false
		System.out.println(A.containsAll(C)); //True
		//containsAll 부분집함
		
		System.out.println(A.addAll(B)); // True;
		System.out.println(A.addAll(C)); //False
		//addAll 합집합
		
		System.out.println(A.retainAll(B)); // True
		System.out.println(A.retainAll(C)); // True
		//retainAll 교집합

		System.out.println(A.removeAll(B));
		System.out.println(A.removeAll(C));
		//removeAll 차집합
		
		Iterator<Integer> hi = A.iterator();
		while(hi.hasNext()) {
			System.out.println(hi.next());
		}
		
	}

}

```
