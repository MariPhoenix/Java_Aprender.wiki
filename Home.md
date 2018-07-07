Welcome to the Java_Aprender wiki!

Average + Scanner 3 numbers option : 


***
`
import java.io.*;
import java.util.Scanner;

public class Solution {

    public static void main(String[] args) throws Exception {
        Scanner input = new Scanner(System.in);
        int num1 = input.nextInt();
        int num2 = input.nextInt();
        int num3 = input.nextInt();

        int nums [] = {num1,num2,num3};
        int result = 0;
        for(int i=0; i<3;i++)
            result = result + nums[i];
        System.out.println("Average is " + result / 3);

    }
}
`