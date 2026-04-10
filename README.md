import javax.swing.*;
import java.awt.Font;
import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.PreparedStatement;

public class FinalQuizGame {

    JFrame frame;
    JLabel questionLabel, timerLabel;
    JTextField nameField;
    JButton startBtn, nextBtn, prevBtn, submitBtn;
    JRadioButton opt1, opt2, opt3, opt4;
    ButtonGroup bg;
    JProgressBar progressBar;

    int index = 0, score = 0, totalTime = 60;
    Timer timer;

    String username = "";
    int[] userAnswers;
    String[][] questions;

    Connection getConnection() {
        try {
            Class.forName("com.mysql.cj.jdbc.Driver");
            return DriverManager.getConnection(
                "jdbc:mysql://127.0.0.1:3306/quizdb?useSSL=false&allowPublicKeyRetrieval=true&serverTimezone=UTC",
                "root",
                "deep"
            );
        } catch (Exception e) {
            JOptionPane.showMessageDialog(null, "DB ERROR: " + e.getMessage());
            return null;
        }
    }

    public FinalQuizGame() {

        frame = new JFrame("Quiz System");
        frame.setSize(800, 550);
        frame.setLayout(null);
        frame.setLocationRelativeTo(null);

        JLabel nameLabel = new JLabel("Enter Your Name");
        nameLabel.setBounds(300, 120, 200, 30);

        nameField = new JTextField();
        nameField.setBounds(300, 160, 200, 35);

        startBtn = new JButton("Start Quiz");
        startBtn.setBounds(330, 210, 140, 40);

        frame.add(nameLabel);
        frame.add(nameField);
        frame.add(startBtn);

        startBtn.addActionListener(e -> {
            username = nameField.getText();

            if (username.trim().isEmpty()) {
                JOptionPane.showMessageDialog(frame, "Enter your name!");
                return;
            }

            showCategory();
        });

        frame.setVisible(true);
        frame.setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
    }

    void showCategory() {
        frame.getContentPane().removeAll();

        JLabel label = new JLabel("Select Category");
        label.setBounds(300, 100, 200, 30);

        JButton general = new JButton("General");
        JButton math = new JButton("Math");
        JButton comp = new JButton("Computer");

        general.setBounds(280, 150, 200, 40);
        math.setBounds(280, 210, 200, 40);
        comp.setBounds(280, 270, 200, 40);

        frame.add(label);
        frame.add(general);
        frame.add(math);
        frame.add(comp);

        general.addActionListener(e -> loadQuiz("general"));
        math.addActionListener(e -> loadQuiz("math"));
        comp.addActionListener(e -> loadQuiz("computer"));

        frame.repaint();
        frame.revalidate();
    }

    void loadQuiz(String type) {

        if (type.equals("general")) {
            questions = new String[][]{
                {"Which direction does the sun rise from?", "North", "South", "East", "West", "East"},
                {"If today is Monday, what day comes after 3 days?", "Wednesday", "Thursday", "Friday", "Sunday", "Thursday"},
                {"Which gas is essential for humans to breathe?", "Carbon Dioxide", "Oxygen", "Nitrogen", "Hydrogen", "Oxygen"},
                {"Which part of plant makes food?", "Root", "Stem", "Leaf", "Flower", "Leaf"},
                {"Which country uses rupee as currency?", "USA", "UK", "India", "Japan", "India"}
            };
        }

        if (type.equals("math")) {
            questions = new String[][]{
                {"What is the next number: 2, 4, 8, 16, ?", "18", "24", "32", "30", "32"},
                {"If 5x = 20, what is x?", "2", "3", "4", "5", "4"},
                {"What is 15% of 200?", "20", "25", "30", "35", "30"},
                {"If a triangle has angles 90°, 45°, 45°, it is?", "Scalene", "Equilateral", "Right-angled", "Obtuse", "Right-angled"},
                {"What is the square root of 144?", "10", "11", "12", "13", "12"}
            };
        }

        if (type.equals("computer")) {
            questions = new String[][]{
                {"Which device performs calculations in a computer?", "Monitor", "Keyboard", "CPU", "Mouse", "CPU"},
                {"Which language is used to style web pages?", "HTML", "Python", "CSS", "C++", "CSS"},
                {"Which memory is temporary?", "Hard Disk", "ROM", "RAM", "SSD", "RAM"},
                {"Which of these is an operating system?", "Google", "Windows", "Java", "HTML", "Windows"},
                {"Which device is used to point and click?", "Keyboard", "Monitor", "Mouse", "Printer", "Mouse"}
            };
        }

        startQuiz();
    }

    void startQuiz() {

        index = 0;
        score = 0;
        totalTime = 60;
        userAnswers = new int[questions.length];

        frame.getContentPane().removeAll();

        questionLabel = new JLabel();
        questionLabel.setBounds(50, 50, 600, 30);

        timerLabel = new JLabel("Time: " + totalTime);
        timerLabel.setBounds(650, 10, 120, 30);

        progressBar = new JProgressBar(0, totalTime);
        progressBar.setValue(totalTime);
        progressBar.setBounds(50, 10, 550, 20);

        opt1 = new JRadioButton();
        opt2 = new JRadioButton();
        opt3 = new JRadioButton();
        opt4 = new JRadioButton();

        opt1.setBounds(100, 120, 500, 30);
        opt2.setBounds(100, 160, 500, 30);
        opt3.setBounds(100, 200, 500, 30);
        opt4.setBounds(100, 240, 500, 30);

        bg = new ButtonGroup();
        bg.add(opt1);
        bg.add(opt2);
        bg.add(opt3);
        bg.add(opt4);

        nextBtn = new JButton("Next");
        prevBtn = new JButton("Prev");
        submitBtn = new JButton("Submit");

        prevBtn.setBounds(200, 320, 120, 40);
        nextBtn.setBounds(340, 320, 120, 40);
        submitBtn.setBounds(480, 320, 120, 40);

        frame.add(questionLabel);
        frame.add(timerLabel);
        frame.add(progressBar);
        frame.add(opt1);
        frame.add(opt2);
        frame.add(opt3);
        frame.add(opt4);
        frame.add(prevBtn);
        frame.add(nextBtn);
        frame.add(submitBtn);

        loadQuestion();
        startTimer();

        nextBtn.addActionListener(e -> {
            saveAnswer();
            if (index < questions.length - 1) index++;
            loadQuestion();
        });

        prevBtn.addActionListener(e -> {
            saveAnswer();
            if (index > 0) index--;
            loadQuestion();
        });

        submitBtn.addActionListener(e -> {
            timer.stop();
            calculateScore();
            finishQuiz();
        });

        frame.repaint();
        frame.revalidate();
    }

    void loadQuestion() {
        bg.clearSelection();

        questionLabel.setText((index + 1) + ". " + questions[index][0]);
        opt1.setText(questions[index][1]);
        opt2.setText(questions[index][2]);
        opt3.setText(questions[index][3]);
        opt4.setText(questions[index][4]);
    }

    void saveAnswer() {
        if (opt1.isSelected()) userAnswers[index] = 1;
        else if (opt2.isSelected()) userAnswers[index] = 2;
        else if (opt3.isSelected()) userAnswers[index] = 3;
        else if (opt4.isSelected()) userAnswers[index] = 4;
        else userAnswers[index] = -1;
    }

    void startTimer() {
        timer = new Timer(1000, e -> {
            totalTime--;
            timerLabel.setText("Time: " + totalTime);
            progressBar.setValue(totalTime);

            if (totalTime <= 0) {
                timer.stop();
                calculateScore();
                finishQuiz();
            }
        });
        timer.start();
    }

    void calculateScore() {
        score = 0;

        for (int i = 0; i < questions.length; i++) {
            int ans = userAnswers[i];
            if (ans != -1 && questions[i][ans].equals(questions[i][5])) {
                score++;
            }
        }
    }

    void finishQuiz() {
        saveToDatabase();

        frame.getContentPane().removeAll();

        JLabel result = new JLabel("Player: " + username + " | Score: " + score);
        result.setFont(new Font("Arial", Font.BOLD, 22));
        result.setBounds(200, 200, 400, 50);

        frame.add(result);
        frame.repaint();
        frame.revalidate();
    }

    void saveToDatabase() {
        try {
            Connection con = getConnection();
            if (con == null) return;

            PreparedStatement pst = con.prepareStatement(
                "INSERT INTO scores(name, score) VALUES(?, ?)"
            );

            pst.setString(1, username);
            pst.setInt(2, score);

            pst.executeUpdate();
            JOptionPane.showMessageDialog(frame, "Saved Successfully!");

            con.close();

        } catch (Exception e) {
            JOptionPane.showMessageDialog(frame, "Error: " + e.getMessage());
        }
    }

    public static void main(String[] args) {
        new FinalQuizGame();
    }
}
