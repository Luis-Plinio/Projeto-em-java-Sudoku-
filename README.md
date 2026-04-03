Sudoku em Java (Terminal)
#Descrição
Este projeto consiste na implementação de um jogo de Sudoku executado no terminal, aplicando conceitos de Programação Orientada a Objetos (POO).

#Código completo do projeto
''Main.java
import service.Game;

public class Main {
    public static void main(String[] args) {
        Game game = new Game(args);
        game.start();
    }
}
model/Cell.java
package model;

public class Cell {
    private int value;
    private boolean fixed;

    public Cell(int value, boolean fixed) {
        this.value = value;
        this.fixed = fixed;
    }

    public int getValue() {
        return value;
    }

    public void setValue(int value) {
        if (!fixed) {
            this.value = value;
        }
    }

    public boolean isFixed() {
        return fixed;
    }
}
model/Board.java
package model;

public class Board {

    private Cell[][] board = new Cell[9][9];

    public Board(String[] args) {
        for (String arg : args) {
            String[] parts = arg.split(";");
            String[] position = parts[0].split(",");
            int row = Integer.parseInt(position[0]);
            int col = Integer.parseInt(position[1]);

            String[] valueData = parts[1].split(",");
            int value = Integer.parseInt(valueData[0]);
            boolean fixed = Boolean.parseBoolean(valueData[1]);

            board[row][col] = new Cell(value, fixed);
        }
    }

    public void printBoard() {
        for (int i = 0; i < 9; i++) {
            if (i % 3 == 0) System.out.println("-------------------------");
            for (int j = 0; j < 9; j++) {
                if (j % 3 == 0) System.out.print("| ");
                int value = board[i][j].getValue();
                System.out.print(value == 0 ? ". " : value + " ");
            }
            System.out.println("|");
        }
        System.out.println("-------------------------");
    }

    public boolean isValidMove(int row, int col, int value) {
        if (board[row][col].isFixed()) return false;

        for (int i = 0; i < 9; i++) {
            if (board[row][i].getValue() == value) return false;
            if (board[i][col].getValue() == value) return false;
        }

        int boxRow = (row / 3) * 3;
        int boxCol = (col / 3) * 3;

        for (int i = boxRow; i < boxRow + 3; i++) {
            for (int j = boxCol; j < boxCol + 3; j++) {
                if (board[i][j].getValue() == value) return false;
            }
        }

        return true;
    }

    public void setValue(int row, int col, int value) {
        board[row][col].setValue(value);
    }

    public boolean isComplete() {
        for (int i = 0; i < 9; i++) {
            for (int j = 0; j < 9; j++) {
                if (board[i][j].getValue() == 0) return false;
            }
        }
        return true;
    }
}
service/Game.java
package service;

import model.Board;

import java.util.Scanner;

public class Game {

    private Board board;
    private Scanner scanner = new Scanner(System.in);

    public Game(String[] args) {
        this.board = new Board(args);
    }

    public void start() {
        while (true) {
            board.printBoard();

            if (board.isComplete()) {
                System.out.println("Parabéns! Você completou o Sudoku!");
                break;
            }

            System.out.println("Digite linha coluna valor:");
            int row = scanner.nextInt();
            int col = scanner.nextInt();
            int value = scanner.nextInt();

            if (board.isValidMove(row, col, value)) {
                board.setValue(row, col, value);
            } else {
                System.out.println("Jogada inválida!");
            }
        }
    }
}''
#Como executar
javac Main.java
java Main "0,0;4,false 1,0;7,false 2,0;9,true ..."
#Observações
O tabuleiro é inicializado via argumentos
Valores iguais a 0 representam células vazias
Células com true não podem ser alteradas# Projeto-em-java-Sudoku-
