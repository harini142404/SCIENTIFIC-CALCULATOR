# SCIENTIFIC-CALCULATOR

import java.awt.*;
import java.awt.event.*;
import javax.swing.*;

public class ScientificCalculator extends JFrame implements ActionListener {
    JTextField num1Field, num2Field;
    JLabel resultLabel;
    JButton addBtn, subBtn, mulBtn, divBtn;
    JButton sqrtBtn, powerBtn, sinBtn, cosBtn, tanBtn, clearBtn;
    public ScientificCalculator() {
        setTitle("Scientific Calculator");
        setSize(500, 400);
        setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
        setLayout(new FlowLayout());
        add(new JLabel("Number 1:"));
        num1Field = new JTextField(10);
        add(num1Field);
        add(new JLabel("Number 2:"));
        num2Field = new JTextField(10);
        add(num2Field);
        addBtn = new JButton("+");
        subBtn = new JButton("-");
        mulBtn = new JButton("*");
        divBtn = new JButton("/");
        sqrtBtn = new JButton("√");
        powerBtn = new JButton("x^y");
        sinBtn = new JButton("sin");
        cosBtn = new JButton("cos");
        tanBtn = new JButton("tan");
        clearBtn = new JButton("Clear");
        JButton[] buttons = {
            addBtn, subBtn, mulBtn, divBtn,
            sqrtBtn, powerBtn, sinBtn, cosBtn, tanBtn, clearBtn
        };
        for (JButton btn : buttons) {
            btn.addActionListener(this);
            add(btn);
        }
        resultLabel = new JLabel("Result: ");
        resultLabel.setFont(new Font("Arial", Font.BOLD, 18));
        add(resultLabel);
        setVisible(true);
    }
    public void actionPerformed(ActionEvent e) {
        try {
            double num1 = 0;
            double num2 = 0;
            if (!num1Field.getText().isEmpty()) {
                num1 = Double.parseDouble(num1Field.getText());
            }
            if (!num2Field.getText().isEmpty()) {
                num2 = Double.parseDouble(num2Field.getText());
            }
            double result = 0;
            if (e.getSource() == addBtn) {
                result = num1 + num2;
            } else if (e.getSource() == subBtn) {
                result = num1 - num2;
            } else if (e.getSource() == mulBtn) {
                result = num1 * num2;
            } else if (e.getSource() == divBtn) {
                if (num2 == 0) {
                    JOptionPane.showMessageDialog(this, "Cannot divide by zero!");
                    return;
                }
                result = num1 / num2;
            } else if (e.getSource() == sqrtBtn) {
                result = Math.sqrt(num1);
            } else if (e.getSource() == powerBtn) {
                result = Math.pow(num1, num2);
            } else if (e.getSource() == sinBtn) {
                result = Math.sin(Math.toRadians(num1));
            } else if (e.getSource() == cosBtn) {
                result = Math.cos(Math.toRadians(num1));
            } else if (e.getSource() == tanBtn) {
                result = Math.tan(Math.toRadians(num1));
            } else if (e.getSource() == clearBtn) {
                num1Field.setText("");
                num2Field.setText("");
                resultLabel.setText("Result: ");
                return;
            }
            resultLabel.setText(String.format("Result: %.4f", result));
        } catch (NumberFormatException ex) {
            JOptionPane.showMessageDialog(this,
                    "Please enter valid numbers only!",
                    "Input Error",
                    JOptionPane.ERROR_MESSAGE);
        }
    }
    public static void main(String[] args) {
        new ScientificCalculator();
    }
}
