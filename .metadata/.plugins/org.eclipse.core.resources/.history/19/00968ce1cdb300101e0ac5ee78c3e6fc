package org.ictkerala.assessment;

import java.util.Scanner;
/* a report card for students based on their marks in 5 subjects
 * To display total marks ,average,grade
 */

public class Gradereport {

	public static void main(String[] args) {
		 Scanner sc = new Scanner(System.in);
		 
	       System.out.println("Enter student name: ");
	       String name = sc.nextLine();
	       System.out.println("Enter student rollnumber: ");
	       int roll = sc.nextInt();

	        int total = 0;
	        int marks;
	        for (int i = 0; i < 5; i++)
	        {
	        	System.out.println("Enter mark: ");
	            marks = sc.nextInt();
	            total += marks;
	        }
	       
	        double average = total / 5.0;

	        //  grade
	        String grade;
	        if (average >= 90)
	            grade = "A+";
	        else if (average >= 80)
	            grade = "A";
	        else if (average >= 70)
	            grade = "B";
	        else if (average >= 60)
	            grade = "C";
	        else if (average >= 50)
	            grade = "D";
	        else
	            grade = "F";

	        // output
	        System.out.println("Student Name: " + name);
	        System.out.println("Roll Number: " + roll);
	        System.out.println("Total Marks: " + total);
	        System.out.println("Average Marks: " + average);
	        System.out.println("Grade: " + grade);

	        sc.close();
	    }
	}

