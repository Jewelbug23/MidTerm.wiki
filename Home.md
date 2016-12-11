public class TicTacToe {
	    private char[][] board; 
	    private char currentPlayerMark;
            public TicTacToe() {
	        board = new char[3][3];
	        currentPlayerMark = 'x';
	        initializeBoard();
	    }

//Set/Rest the board back to all empty values.
public void initializaBoard() {

    //Loop through rows
    for (int i = O; i < 3; i++) {
    
        //Loop through columns
        for (int j = O; j < 3; j++) {
            board[i] [j] = '-';

