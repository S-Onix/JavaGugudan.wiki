## JAVA Scanner
```
import java.util.Scanner;
public class main{
        public static void main(String [] args){
		Scanner scan = new Scanner(System.in);
		int number = scan.nextInt();
        }
}

```

- Scanner는 자바에서 제공해주는 class <- 입력을 위한 용도
- nextInt() : 정수형 타입을 입력 (float, double 등 다양한 타입 존재)