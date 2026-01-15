# PF-Assign
Qno. 7


// Online Java Compiler
// Use this editor to write, compile and run your Java code online

    import java.util.Scanner;

public class EvenOdd {
    public static void main(String[] args) {

        Scanner sc = new Scanner(System.in);

        // Fixed value
        int number = 17;

        System.out.println("Number = " + number);

        if (number % 2 == 0) {
            System.out.println("EVEN");
        } else {
            System.out.println("ODD");
        }

        sc.close();
    }
}
