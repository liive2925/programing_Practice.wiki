## 제목
자바 구구단 연습
* import java.util.Scanner
* if(조건)
*while(조건)
```

package java2;
import java.util.Scanner;
public class sq99 {
	public static void main(String[] args) {
		System.out.println("구구단 중 출력할 단은?:");
		Scanner scanner=new Scanner(System.in);
		int number= scanner.nextInt();
		if(number<2)
		{
			System.out.println("값의 입력범위가 잘못되었습니다");
		}
		else if(number>9)
		{
			System.out.println("값의 입력범위가 잘못되었습니다");
		}
		else {
			
		int i = 1;
		while(i<10) {
			System.out.println(number*i);
			i=i+1;
		}
		for(int j=10; j<20;j++) {
			System.out.println(number*j);
		}
		}

	}

}

```