## 제목
자바 구구단 연습
* import java.util.Scanner
```
package java2;
import java.util.Scanner;
public class sq99 {
	public static void main(String[] args) {
		System.out.println("구구단 중 출력할 단은?:");
		Scanner scanner=new Scanner(System.in);
		int number= scanner.nextInt();
		System.out.println(number*1);
		System.out.println(number*2);
		System.out.println(number*3);
		System.out.println(number*4);
		System.out.println(number*5);
		System.out.println(number*6);
		System.out.println(number*7);
		System.out.println(number*8);
		System.out.println(number*9);

	}

}
```