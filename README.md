# halfpyramid.java
public class Halfpyramid{
  
  /**
   * Main method - entry point of the program
   * @param args command line arguments (not used)
   */
  public static void main (String[] args ){
    
   // Define the number of rows for the pyramid
    int rows = 5;
    
  // Outer loop: controls the number of rows (1 to 5)
    for(int i = 1; i <= rows; i++){
      
  // Inner loop: prints stars for each row
      // Number of stars in each row equals the row number
      for(int j = 1; j <= i; j++){
        System.out.print("*"); // Print star without newline
      }
      
   // Move to next line after completing each row
      System.out.println();
    }
  }
}
