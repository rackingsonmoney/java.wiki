잔돈계산
============
```import java.util.Scanner;

public class exercise16 {
	public static void main(String[] args) {
		Scanner k = new Scanner(System.in);
		System.out.println("거스름돈 계산");
		int myMoney = k.nextInt();
		int count = 0;
		if (myMoney >= 50000) {
			count = myMoney / 50000;
			System.out.println("5만원권" + count + "장");
			myMoney %= 50000;
		}
			
			if (myMoney >= 10000) {
				count = myMoney / 10000;
				System.out.println("1만원권" + count + "장");
				myMoney %= 10000;
	}
			if (myMoney >= 5000) {
				count = myMoney / 5000;
				System.out.println("5천원권" + count + "장");

}
}
}
```

홀짝
========================
```
import java.util.Random;
import java.util.Scanner;

public class exercise15 {
	public static void main(String[] args) {
		Scanner k = new Scanner(System.in);
		Random r = new Random();
		
		int comNum = r.nextInt(2)+1;
		/* 니컴 내컴
		 *  홀  홀 정답
		 *  짝  짝 정답
		 *	홀  짝 오답 
		 *  짝  홀 오답
		 */
		System.out.println(comNum);
		System.out.println("1.홀 , 2.짝");
		int myNum = k.nextInt();
		
		if (comNum == 1 && myNum %2 == 1) {
			System.out.println("정답");
			
		}if (comNum == 2 && myNum %2 == 0) {
			System.out.println("정답");
			
		}if (comNum == 1 && myNum %2 == 0) {
			System.out.println("오답");
			
		}if (comNum ==2 && myNum %2 == 1) {
			System.out.println("오답");
			
		}
		
		
		
		
	}

}
```