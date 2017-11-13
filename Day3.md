## JAVA 반복문 (loop)

```
//참이 아닐 경우 반복문을 빠져나온다.
//1~9까지 반복

int i = 1;
while(i <10){
    System.out.println(6 * i);
    i = i + 1; 
}

```

- 반복적인 부분을 추상화하여 코딩하는 능력 요구

```

for(int i = 1; i < 10 ; i ++){
    System.out.println(6 * i);
}

```

- 대부분은 for문을 이용하여 코딩
- for문 안의 조건은 반복되므로 실행속도를 최대한 높이기 위해서는 메서드 중복 호출을 줄인다.
- for문은 while문에 비해 변수의 범위관리에 유리함
