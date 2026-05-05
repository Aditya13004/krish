package SecondSem; 
 
import java.applet.*; 
import java.awt.*; 
import java.awt.event.*; 
 
// To demonstrate the working of Keyboard Events 
 
public class KeyboardEvents extends Applet implements KeyListener , ActionListener  
{ 
 Label purpose; 
 char keyChar = ' '; 
 int  number = 0; 
 String string1 = " ", string2 = " ", string3 = " ", string4 = " "; 
 Button  start; 
 public void init()  // Note you should be able to requestFocus() in init (see below) but due to a  
                            // glitch this will only work if a start  button press actually activates     
                 
 { 
 requestFocus();  // should make the applet the active component for Key events 
 start = new Button("START");   
 add(start); 
 start.addActionListener(this); 
 addKeyListener(this);  // allow applet to process Key events 
 purpose = new Label("The purpose of this program is to show how Keyboard Events work"); 
 add(purpose);  
 }                       // end init 
  
 // All keyboard events must include all  methods below: 
public void keyPressed(KeyEvent e) 
 { 
 number++;    // add 1 to count of key presses 
 string1 = e.getKeyText(e.getKeyCode()); // show
 if(e.getKeyCode() == e.VK_UP)   // see if UP arrow key is pressed 
 string2 = "Up Arrow key"; 
 if(e.getKeyCode() == e.VK_DOWN)  // see if DOWN arrow key is pressed 
 string2 = "Down Arrow key"; 
 if(e.getKeyCode() == e.VK_LEFT)  
 string2 = "Left Arrow key"; 
 if(e.getKeyCode() == e.VK_RIGHT)  // see if Right arrow key is pressed 
 string2 = "Right Arrow key"; 
 if(e.getKeyCode() == e.VK_ENTER)          // see if ENTER key is pressed 
 string2 = "Enter key"; 
 repaint(); 
 
 }                                                                              // end keyPressed 
  
 public void keyReleased(KeyEvent e) 
 { 
 string4 = e.getKeyText(e.getKeyCode()); 
 repaint(); 
 
 }                                                                                   // end keyReleased 
  
 
 public void keyTyped(KeyEvent e) 
 { 
 keyChar = e.getKeyChar();  // to get the actual Unicode character typed 
 if(keyChar == 'x') 
            string3 = "The key lower case x was pressed"; 
     repaint(); 
 
 }                                                            // end keyTyped 
  
 public void paint(Graphics g) 
 { 
 g.drawString("Number of keys pressed is : " + number, 20, 60); 
 g.drawString("Character pressed is : " + keyChar, 20,80); 
 g.drawString("Key pressed is : " + string1, 20, 100); 
 g.drawString("Key released is : " + string4, 20, 120); 
 g.drawString("Action key pressed is : " + string2, 20, 140); 
            g.drawString(string3, 20, 160); 
  
 }                                                                                                        // end paint 
 
 public void actionPerformed(ActionEvent e) 
 { 
  requestFocus(); 
 
 }        // end actionPerformed 
 
} 

2**

package PracticalSecondSem;
import java.awt.*; 
import java.awt.event.*; 
public class MouseListenerExample extends Frame implements MouseListener{ 
 Label l; 
 MouseListenerExample(){ 
 addMouseListener(this); 
 l=new Label(); 
 l.setBounds(20,50,100,20); 
 add(l); 
 setSize(300,300); 
 setLayout(null); 
 setVisible(true); 
 } 
 public void mouseClicked(MouseEvent e) { 
 l.setText("Mouse Clicked"); 
 } 
 public void mouseEntered(MouseEvent e) { 
 l.setText("Mouse Entered"); 
 } 
 public void mouseExited(MouseEvent e) { 
 l.setText("Mouse Exited"); 
 setVisible(false); 
 } 
 public void mousePressed(MouseEvent e) { 
 l.setText("Mouse Pressed"); 
 } 
 public void mouseReleased(MouseEvent e) { 
 l.setText("Mouse Released"); 
 } 
public static void main(String[] args) { 
 new MouseListenerExample(); 
} 
}

3**
import javax.swing.*;
import java.awt.*;
import java.awt.event.*;
import java.io.*;
public class StudentResult {
// Function to write a student information in JFrame and storing it in a file
public static void StudentInfo()
{// Creating a new frame using JFrame
JFrame f = new JFrame("Student Result Form"); 
// Creating the labels
JLabel l1, l2, l3, l4, l5,l6,l7,l8,l9;
// Creating three text fields for student name, college mail ID and for Mobile No
JTextField t1, t2, t3,t4,t5,t6,t7;
// Creating two JComboboxes for Branch and for Section
JComboBox j1, j2;
// Creating two buttons
JButton b1, b2;
// Naming the labels and setting
// the bounds for the labels
l1 = new JLabel("Student Name:");
l1.setBounds(50, 50, 100, 30);
l2 = new JLabel("Branch:");
l2.setBounds(50, 100, 120, 30);
l3 = new JLabel("Div :");
l3.setBounds(400, 50, 50, 30);
l4 = new JLabel("Roll no:");
l4.setBounds(400, 100, 70, 30);
l5 = new JLabel(" MC:");
l5.setBounds(400, 150, 70, 30);
l6 = new JLabel("EMF:");
l6.setBounds(50, 150, 70, 30);
l7 = new JLabel("FJP:");
l7.setBounds(400, 200, 70, 30);
l8 = new JLabel("DC:");
l8.setBounds(50, 200, 70, 30); D. Y. Patil College of Engineering, Akurdi, Pune-411 044
Department of Electronics & Telecommunication Engineering
Subject: Advanced Java Programming Lab (Elective - II) (304198)(C)
Exp. No.3
5
l9 = new JLabel("DBMS:");
l9.setBounds(400, 250, 70, 30);
// Creating the textfields and
// setting the bounds for textfields
t1 = new JTextField();
t1.setBounds(150, 50, 130, 30);
t2 = new JTextField();
t2.setBounds(450, 100, 130, 30);
t3 = new JTextField();
t3.setBounds(450, 150, 130, 30);
t4 = new JTextField();
t4.setBounds(100, 150, 130, 30);
t5 = new JTextField();
t5.setBounds(450, 200, 130, 30);
t6 = new JTextField();
t6.setBounds(100, 200, 130, 30);
t7 = new JTextField();
t7.setBounds(450, 250, 130, 30);
// Creating two string arrays one for
// braches and other for sections
String s1[ ]
= { " ", "CSE", "ECE", "EEE",
"CIVIL", "MECH", "Others" };
String s2[ ]
= { " ", "Div-A", "Div-B", "Div-C"};
// Creating two JComboBoxes for selecting branch and other for selecting the section
// and setting the bounds
j1 = new JComboBox(s1);
j1.setBounds(100, 100, 100, 30);
j2 = new JComboBox(s2);
j2.setBounds(470, 50, 140, 30);
// Creating one button for Saving and other button to close
// and setting the bounds
b1 = new JButton("Save");
b1.setBounds(150, 300, 70, 30);
b2 = new JButton("Close");
b2.setBounds(420, 300, 70, 30); D. Y. Patil College of Engineering, Akurdi, Pune-411 044
Department of Electronics & Telecommunication Engineering
Subject: Advanced Java Programming Lab (Elective - II) (304198)(C)
Exp. No.3
6
// Adding action listener
b1.addActionListener(new ActionListener() {
public void actionPerformed(ActionEvent e)
{
// Getting the text from text fields
// and JComboboxes
// and copying it to a strings
String s1 = t1.getText();
String s2 = t2.getText();
String s3 = j1.getSelectedItem() + "";
String s4 = j2.getSelectedItem() + "";
String s5 = t3.getText();
String s6 = t4.getText();
String s7 = t5.getText();
String s8 = t6.getText();
String s9 = t7.getText();
String res="";
if (e.getSource() == b1) {
res=res+"Name is: "+ s1 + " | ";
res=res+ "Roll no is:"+s2 + " | ";
res=res+"Branch is:"+ s3 + " | ";
res=res+"Division is:"+ s4 + " | ";
res=res+"Marks of MC is:"+s5 + " | ";
res=res+"Marks of EMF is:"+s6 + " | ";
res=res+"Marks of DC is:"+s7 + " | ";
res=res+"Marks of FJP is:"+s8 + " | ";
res=res+"Marks of DBMS is:"+s9 + " | ";
// Shows a Pop up Message when save button is clicked
JOptionPane.showMessageDialog(f,"Successfully Saved,:)");
f.dispose();
new ResultForm(res);
}
}
});
// Action listener to close the form D. Y. Patil College of Engineering, Akurdi, Pune-411 044
Department of Electronics & Telecommunication Engineering
Subject: Advanced Java Programming Lab (Elective - II) (304198)(C)
Exp. No.3
7
b2.addActionListener(new ActionListener() {
public void actionPerformed(ActionEvent e)
{
f.dispose();
}
});
// Default method for closing the frame
f.addWindowListener(new WindowAdapter() {
public void windowClosing(WindowEvent e)
{
System.exit(0);
}
});
// Adding the created objects
// to the frame
f.add(l1);
f.add(t1);
f.add(l2);
f.add(t2);
f.add(l3);
f.add(j1);
f.add(l4);
f.add(j2);
f.add(l5);
f.add(t3);
f.add(l6);
f.add(t4);
f.add(l7);
f.add(t5);
f.add(l8);
f.add(t6);
f.add(l9);
f.add(t7);
f.add(b1);
f.add(b2);
f.setLayout(null);
f.setSize(3000, 3000);
f.setVisible(true);
}
// Driver code D. Y. Patil College of Engineering, Akurdi, Pune-411 044
Department of Electronics & Telecommunication Engineering
Subject: Advanced Java Programming Lab (Elective - II) (304198)(C)
Exp. No.3
8
public static void main(String args[])
{
StudentInfo();
}
}
class ResultForm extends JFrame {
public ResultForm(String res){
super("Result Form");
Label l1=new Label(res);
add(l1);
setSize(3000,3000);
setVisible(true);
}
}

5** 
PalindromeClass
package rmi;
import java.rmi.*;
import java.rmi.server.*;
public class PalindromeClass extends UnicastRemoteObject implements Remote, 
PalindromeInterface{
PalindromeClass() throws RemoteException{
super();
}
public String palindromeCheck(String s) {
String rev = "";
for (int i = s.length()-1; i>=0; i--) {
rev += s.charAt(i);
}
if (s.equals(rev)) {
String k = "The word " + s + " is a palindrome !";
return k;
}
else {
String k = "The word " + s + " is not a palindrome !";
return k;
} } }
PalindromeInterface
package rmi;
import java.rmi.Remote;
import java.rmi.RemoteException;
public interface PalindromeInterface extends Remote{
public String palindromeCheck(String s) throws RemoteException;
}
PalindromeServer
package rmi;
import java.rmi.*;
import java.rmi.registry.LocateRegistry;
import java.rmi.registry.Registry;
public class PalindromeServer {
public static void main(String[] args) throws Exception{
Registry reg = LocateRegistry.createRegistry(5000);
PalindromeInterface obj = new PalindromeClass();
reg.bind("XYZ", obj);
System.out.println("Server is running.. ");
} } D. Y. Patil College of Engineering, Akurdi, Pune-411 044
 
Department of Electronics & Telecommunication Engineering
Subject: Advanced Java Programming Lab (Elective - II) (304198)(C)
Exp. No.5
8
PalindromeClient
package rmi;
import java.rmi.*;
import java.rmi.registry.*;
public class PalindromeClient {
public static void main(String[] args) throws Exception{
PalindromeInterface obj1 = (PalindromeInterface)Naming.lookup("rmi://localhost:5000/XYZ");
 String ans1 = obj1.palindromeCheck("HELLO");
 String ans2 = obj1.palindromeCheck("RACECAR");
 String ans3 = obj1.palindromeCheck("MADAM");
 String ans4 = obj1.palindromeCheck("NAYAN");
 String ans5 = obj1.palindromeCheck("ANCHAL");
 System.out.println(ans1);
 System.out.println(ans2);
 System.out.println(ans3);
 System.out.println(ans4);
 System.out.println(ans5);
 }
}
6**
import java.io.*; 
import java.net.*; 
public class InetDemo {
public static void main(String[] args) {
try{ 
InetAddress ip=InetAddress.getByName("dypcoeakurdi.ac.in"); 
 
System.out.println("Host Name: "+ip.getHostName()); 
System.out.println("IP Address:"+ip.getHostAddress()); 
}
catch(Exception e)
{
System.out.println(e);
} 
} 
}

package AdvancedJava;
import java.io.*;
import java.net.*;
import java.util.*;
public class InetDemo2 {
public static void main(String[] args) throws UnknownHostException
{
// To get and print InetAddress of Local Host
InetAddress address1 = InetAddress.getLocalHost();
System.out.println("InetAddress of Local Host : " + address1);
 // To get and print InetAddress of Named Host
 InetAddress address2 = InetAddress.getByName("45.22.30.39");
System.out.println("InetAddress of Named Host : " + address2); 
 // To get and print ALL InetAddresses of Named Host
 InetAddress address3[] = InetAddress.getAllByName("172.19.25.29");
for (int i = 0; i < address3.length; i++) {
System.out.println( "ALL InetAddresses of Named Host : " + address3[i]);
}
// To get and print InetAddresses of D. Y. Patil College of Engineering, Akurdi, Pune-411 044
 
Department of Electronics & Telecommunication Engineering
Subject: Advanced Java Programming Lab (Elective - II) (304198)(C)
Exp. No.6
6
// Host with specified IP Address
byte IPAddress[] = { 125, 0, 0, 1 };
InetAddress address4 = InetAddress.getByAddress(IPAddress);
System.out.println("InetAddresses of Host with specified IP Address : " + address4);
// To get and print InetAddresses of Host
// with specified IP Address and hostname
byte[] IPAddress2 = { 105, 22, (byte)223, (byte)186 };
InetAddress address5 = InetAddress.getByAddress( "engg.dypvp.edu.in", IPAddress2);
System.out.println("InetAddresses of Host with specified IP Address and hostname : " + address5);
}}
