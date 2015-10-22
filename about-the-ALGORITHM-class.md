Purpose
> The ALGORITHM class contains implementations of findMin/Max, count occurrences, linear search  



    import javax.swing.JOptionPane;  // include library to display user interface

    public class ALGORITHM  {        // start of class

    private DATA[] dataList;         // array for DATA objects

### constructor  

    public ALGORITHM()
    {
        // set the size of the array
        dataList = new DATA[200];
    }

### setUpDataList  

> populate the array with DATA objects  

    public void setUpDataList()
    {
        for (int i=0; i<200; i++) {
            //create a new DATA object and store in next array position
            dataList[i] = new DATA();
            System.out.print(dataList[i].getData());
        }
        System.out.println();
    }

* `for (int i=0; i<200; i++) {..}` Uses a fixed loop to repeat for each element in the array
* `dataList[i] = new DATA();` Creates a new object instance of DATA class and store in array at position index i
* `System.out.print(dataList[i].getData());` display the new letter for the user to help with search

### findMinData  

> standard algorithm to find smallest value, tracking position of value  

    public void findMinData()
    {
        // choose position of first value
        int minDataPosition = 0;

        // repeat for the rest of the array
        for (int i=1; i<200; i++) {

            //compare current value with best value
            if (dataList[i].getData() < dataList[minDataPosition].getData()) {
                // update the position of the best value
                minDataPosition = i;
            }
        }

        // display results: position and the best (max) value
        System.out.print("Position is:" + minDataPosition + " , Value is:");
        dataList[minDataPosition].displayData();
        System.out.println();
    }

### countValue  

    public void countValue() {
        // set the count to start at 0
        int count = 0;
        // ask user for a target character to count
        char target = enterChar();
        // loop for each item in the array
        for (int i = 0; i < 200; i++)
        {
            // decide if item at current index position matches target
            if (dataList[i].getData() == target )
            {
                // add 1 to count
                count = count +1;
            }
        }

        // display the final count
        System.out.println("Total is : " + count);
    }

### enterChar  

> function used by search to allow the user to choose search target

    private char enterChar() {
        char userChar = JOptionPane.showInputDialog("Enter character").charAt(0);
        return userChar;
    }

### searchA  

> basic search, examines every element, uses a flag to record a find, check the flag at the end to decide which message to display.  

    public void searchA() {
        // ask the user to key in a target character
        char target = enterChar();
        // clear the found flag, target not yet found
        boolean found = false;
        // loop for each position in the array
        for (int i=0; i<200; i++) {
            // decide if item at current index position matches target
            if(dataList[i].getData() == target) {
                // set the found flag, target has been found
                found = true;
            }
        }

        // decide if the target was found
        if (found) {
            //display success message with target
            System.out.println("Found " + target);
        } else {
            // display not found message
            System.out.println("Not Found " + target);
        }
    }

### searchB  

> This version will display the position every time the target appears, also uses the flag so that a suitable message is displayed if the target is not in the list.  

    public void searchB() {

        char target = enterChar();

        boolean found = false;

        long startTime = System.nanoTime();

        for (int i=0; i<200; i++) {
            if(dataList[i].getData() == target) {
                found = true;
                System.out.println("Found " + target +" at " + i);
            }
        }

        if (!found) {
            System.out.println("Not Found " + target);
        }

        long estimatedTime = System.nanoTime() - startTime;
        System.out.println("Time " + estimatedTime);

    }

### searchC  

> This version stops the search as soon as the target is found. A conditional loop is used. A complex condition checks how many elements have been examined and whether the target has been found.  

    public void searchC() {
        char target = enterChar();         // call the data entry function, store the result
        boolean found = false;             // initialise found flag
        int index = 0;                     // initialise array index
        int listLimit = dataList.length;   // calculate the length of the array

        long startTime = System.nanoTime();

        do {
            if(dataList[index].getData() == target) {
                found = true;
                System.out.println("Found " + target +" at " + index);
            }
            index++;                       // increment the index
                // complex condition: not reached end of array AND target not found
        } while ((index<listLimit) && (found != true));

        if (!found) {
            System.out.println("Not Found " + target);
        }

        long estimatedTime = System.nanoTime() - startTime;
        System.out.println("Time " + estimatedTime);
    }

* `int index = 0;` the index must be coded explicitly in a conditional loop.  
* `int listLimit = dataList.length;` alternative to "hard coding" `listLimit = 200;`  
* `do {...} while ((index<listLimit) && (found != true));` condition may go at the start or the end of the loop, the condition continues repeating as long as not yet reached the end AND target not found.  
* `index++;`  the index is explicitly incremented in a conditional loop.  