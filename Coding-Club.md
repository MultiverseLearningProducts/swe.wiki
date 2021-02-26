## 26/02/21

### FizzBuzz
JavaScript version - https://repl.it/talk/share/FizzBuzz/124765

Java version:
```java
for(int n = 1;n < 100;n++) {
  if (n%5 == 0 && n%3 == 0) {
    System.out.println("FizzBuzz");
  } else if (n%5 == 0) {
    System.out.println("Buzz");
  } else if (n%3 == 0) {
    System.out.println("Fizz");
  } else {
    System.out.println(n);
  }
}
```

### Java Starter

```java
class Looper {

  public static void main(String[] args) {

    String[] animals = {"tiger", "cat", "dog", "lion"};

    // output the list in order
    for (int i = 0; i<animals.length; i++) {
      System.out.println("Animal name: "+animals[i]);
    }

    // TODO now try to output the list in reverse order!

}

```
### JavaScript Starter
```js
const animals = ["tiger", "cat", "dog", "lion"]

for (i = 0; i<animals.length; i++) {
  console.log("Animal name: "+animals[i]);
}

// TODO now try to output the list in reverse order!
```

### Relevant Katas
https://github.com/MultiverseLearningProducts/swe/wiki/Learning-Java#for-loops-and-array-looping