Welcome to the 3D-Fysikmotor wiki!

//////////////////////////////////////////////////////////////////////////////////////////////////////////////////
MainPanel.java

package pkg3dstuff;

import java.awt.*;
import java.awt.event.KeyEvent;
import java.awt.event.KeyListener;
import java.awt.event.MouseEvent;
import java.awt.event.MouseListener;
import java.awt.event.MouseMotionListener;
import java.awt.image.BufferedImage;
import javax.swing.*;

public class MainPanel extends JPanel implements Runnable, MouseListener, MouseMotionListener, KeyListener{
    
    BufferedImage canvas = new BufferedImage(1920, 1080, BufferedImage.TYPE_INT_ARGB);
    
   
    
    
    public MainPanel() {
        
        new Thread(this).start();
        addMouseListener(this);
        addMouseMotionListener(this);
        addKeyListener(this);
        
    }

    
    public void run(){
        while (true) {
            requestFocus();
            repaint();
            try {
                Thread.sleep(1);
            } catch (Exception e) {
            }
        }
    }

    Color[] originalColors = {new Color(100,100,100)};
    static double[][] originalNodes = {{0,0,0}};
    static int[][] originalEdges = {};
    static double[][] originalSphereNodes = {{0,0,0}};
    Color[] colors = originalColors;
    double[][] SphereNodes = originalSphereNodes;
    double[][] nodes = originalNodes;
    
    int[][] edges = originalEdges;
    
    double mouseX, mouseY, pMouseX, pMouseY;
    double mouseXMovedDist;
    double mouseYMovedDist;
    
    double mouseMovedXTotal;
    double mouseMovedYTotal;
    
    double[][] sphereDistanceMoved = {
        {0,0,0},
        {0,0,0},
{0,0,0},
{0,0,0},
    };
    
    double[][] screenDistanceMoved = {{0,0,0}};
    
    double[][] sphereSpeed = {
        {0,0,0},
        {0,0,0},
{0,0,0},
{0,0,0},
    };
    
    
    int a = 0;
    static boolean forwardPressed = false;
    static boolean rightPressed = false;
    static boolean backwardPressed = false;
    static boolean leftPressed = false;
    static boolean upPressed = false;
    static boolean downPressed = false;
    

    void draw() {
        Graphics g = canvas.getGraphics();
        g.setColor(Color.WHITE);
        g.fillRect(0,0,1920,1080);
        
        //sphereInfo[i][0] = position       (double[]);
        //sphereinfo[i][1] = radius         (double);
        //sphereInfo[i][2] = acceleration       (double[]);
        //sphereInfo[i][3] = speed          (double[]);
        //sphereInfo[i][4] = distanceMoved; (double[]);
        //sphereInfo[i][5] = mass           (double);
        //////sphereInfo[i][5] = rotation           (double);
        
        double[][][] sphereInfo = {
        //    0                 1      2          3                  4                5
            {{ 200, -150, 0}, {50}, {0,0,0}, sphereSpeed[0], sphereDistanceMoved[0], {1}},  
            {{ 100, -100, 0}, {50}, {0,0,0}, sphereSpeed[1], sphereDistanceMoved[1], {1}}, 
            {{ 100, -100, 40}, {50}, {0,0,0}, sphereSpeed[2], sphereDistanceMoved[2], {1}}, 
            {{ 100, -200, 500}, {50}, {0,0,0}, sphereSpeed[3], sphereDistanceMoved[3], {1}}, 
            
        };
        
//        Object.StuckSpring(sphereInfo[0], new double[] {0,-400,200}, 0.1, 0.1, 100, mouseMovedXTotal, mouseMovedYTotal , g);
//        Object.Spring(sphereInfo[1], sphereInfo[2], 0.1, 1, 1, mouseMovedXTotal, mouseMovedYTotal , g);
//        Object.Spring(sphereInfo[0], sphereInfo[1], 10, 1, 1, mouseMovedXTotal, mouseMovedYTotal , g);
        Object.Spring(sphereInfo[1], sphereInfo[0], 1, 1, 1, mouseMovedXTotal, mouseMovedYTotal , g);
        Object.StuckSpring(sphereInfo[0], new double[]{100,-300,100}, 0.3, 1, 1, mouseMovedXTotal, mouseMovedYTotal , g);
        Object.StuckSpring(sphereInfo[0], new double[]{500,-300,100}, 0.3, 1, 1, mouseMovedXTotal, mouseMovedYTotal , g);
        AllClasses.doASDFSPACESHIFTPressed(sphereDistanceMoved, screenDistanceMoved);

        //AllClasses.checkSphereColision(sphereInfo);
        AllClasses.groundColission(sphereInfo, screenDistanceMoved);
        
        
        
        
        for (int i = 0; i < sphereInfo.length; i++) {
            AllClasses.addGravity(sphereInfo[i]);
            Object.Sphere(new double[][] {sphereInfo[i][0]}, sphereInfo[i][4] ,Object.CreateSphere((int)sphereInfo[i][1][0], SphereNodes), sphereInfo[i][2], mouseMovedXTotal, mouseMovedYTotal , colors, g); 

            AllClasses.accelerateSphere(sphereInfo[i]);
            
            AllClasses.moveSphere(sphereInfo[i]);
        }
    }
    

    public void paint(Graphics g) {
        draw();
        g.drawImage(canvas, 0, 0, this);
    }

    @Override
    public void mouseClicked(MouseEvent e) {
        
    }

    @Override
    public void mousePressed(MouseEvent e) {
        mouseX = e.getX();
        mouseY = e.getY();
        pMouseX = mouseX;
        pMouseY = mouseX;
    }

    @Override
    public void mouseReleased(MouseEvent e) {
        
    }

    @Override
    public void mouseEntered(MouseEvent e) {
    }

    @Override
    public void mouseExited(MouseEvent e) {
    }

    @Override
    public void mouseDragged(MouseEvent e) {
        
        pMouseX = mouseX;
        pMouseY = mouseY;
        mouseX = e.getX();
        mouseY = e.getY();
        
        
        
        
        mouseXMovedDist = AllClasses.mouseYMovedDist(e.getY(), pMouseY);
        mouseYMovedDist = AllClasses.mouseXMovedDist(e.getX(), pMouseX);
        
        mouseMovedXTotal += mouseXMovedDist;
        mouseMovedYTotal += mouseYMovedDist;
        
//            AllClasses.rotateX(mouseXMovedDist / 360 * 3  , nodes);
//            AllClasses.rotateY(mouseYMovedDist / 360 * 3 , nodes);
    }

    @Override
    public void mouseMoved(MouseEvent e) {
    }

    @Override
    public void keyTyped(KeyEvent e) {
        if(e.getKeyCode() == KeyEvent.VK_UP){
            
        }
    }

    @Override
    public void keyPressed(KeyEvent e) {
       AllClasses.checkKeyPressedForMovement(e);
    }

    @Override
    public void keyReleased(KeyEvent e) {
        AllClasses.checkKeyReleasedForMovement(e);
    }

}

//////////////////////////////////////////////////////////////////////////////////////////////////////////////////

AllClasses

/*
 * To change this license header, choose License Headers in Project Properties.
 * To change this template file, choose Tools | Templates
 * and open the template in the editor.
 */
package pkg3dstuff;

import java.awt.Color;
import java.awt.Graphics;
import java.awt.List;
import java.awt.event.KeyEvent;
import java.util.ArrayList;
import java.util.Arrays;
import static pkg3dstuff.MainPanel.forwardPressed;

/**
 *
 * @author joagra458
 */
public class AllClasses {
    static Color[] addColors(Color[] colors, Color addedColor){
        Color[] newColorArr= Arrays.copyOf(colors, colors.length+1);
        newColorArr[colors.length]= addedColor;
        colors= newColorArr;
        return colors;
    }
    
    static int[][] addEdges(int[][] edges, int[] addedEdge){
        if(addedEdge[0] > 1){
            int[][] newEdgeArr= Arrays.copyOf(edges, edges.length+1);
            newEdgeArr[edges.length]= addedEdge;
            edges= newEdgeArr;
        }
        return edges;
    }
    
    static double[][] addDoubleArray(double[][] nodes, double[] addedNode){
        double[][] newNodeArr= Arrays.copyOf(nodes, nodes.length+1);
        newNodeArr[nodes.length]= addedNode;
        nodes= newNodeArr;
        return nodes;
    };
    
    static double[][][] addSecondDoubleArray(double[][][] nodes, double[][] addedNode){
        double[][][] newNodeArr= Arrays.copyOf(nodes, nodes.length+1);
        newNodeArr[nodes.length]= addedNode;
        nodes= newNodeArr;
        return nodes;
    };
    
    static void drawEdges(double  x, double y, double z, int[][] edges, double[][] nodes, Graphics g, Color[] color){
        int fov = 1920;
        for (int i=0; i<edges.length; i++) {
            int n0 = edges[i][0];
            int n1 = edges[i][1];
            double[] node0 = nodes[n0];
            double[] node1 = nodes[n1];
            g.setColor(color[i]);
            
                   
                    
            
            int p00 = (int)(fov * (node0[0] + x) / (fov + node0[2] + z));
            int p01 = (int)(fov * (node0[1] + y) / (fov + node0[2] + z));
            
            int p10 = (int)(fov * (node1[0] + x) / (fov + node1[2] + z));
            int p11 = (int)(fov * (node1[1] + y) / (fov + node1[2] + z));
            
            //if(node0[2] + z > 0 && node1[2] + z > 0){
                g.drawLine(p00 + Main.width / 2, p01 + Main.height / 2, p10 + Main.width / 2, p11 + Main.height / 2);
            //}
            
        }

    }
    
    static void drawSprings(double[] position1, double[] position2, Graphics g){
        int fov = 1920;
        int p1x = (int)(fov * (position1[0]) / (fov + position1[2]));
        int p1y = (int)(fov * (position1[1]) / (fov + position1[2]));
            
        int p2x = (int)(fov * (position2[0]) / (fov + position2[2]));
        int p2y = (int)(fov * (position2[1]) / (fov + position2[2]));
        
        g.setColor(Color.BLACK);
        
        g.drawLine(p1x + Main.width / 2, p1y + Main.height / 2, p2x + Main.width / 2, p2y + Main.height / 2);
    }

    static void drawFaces(int[][] faces, double[][] nodes, Graphics g, Color[] color){
        int fov = 1920;
        for(int i = 0; i < faces.length; i ++){
            if(faces[i].length == 3){
                int n0 = faces[i][0];
                int n1 = faces[i][1];
                int n2 = faces[i][2];
                
                double[] node0 = nodes[n0];
                double[] node1 = nodes[n1];
                double[] node2 = nodes[n2];
                
                int p00 = (int)(fov * node0[0] / (fov + node0[2]));
                int p01 = (int)(fov * node0[1] / (fov + node0[2]));
                
                int p10 = (int)(fov * node1[0] / (fov + node1[2]));
                int p11 = (int)(fov * node1[1] / (fov + node1[2]));
                
                int p20 = (int)(fov * node2[0] / (fov + node2[2]));
                int p21 = (int)(fov * node2[1] / (fov + node2[2]));
                
                g.drawLine(p00 + 700, p01 + 700, p10 + 700, p11 + 700);
                g.drawLine(p10 + 700, p11 + 700, p20 + 700, p21 + 700);
                g.drawLine(p20 + 700, p21 + 700, p00 + 700, p01 + 700);
                
                int a = (int)(Math.sqrt(Math.pow(p00 - p10, 2) + Math.pow(p01 + p11, 2))+ 0.5) ;
                int b = (int)(Math.sqrt(Math.pow(p10 - p20, 2) + Math.pow(p11 + p21, 2))+ 0.5) ;
                int c = (int)(Math.sqrt(Math.pow(p20 - p00, 2) + Math.pow(p21 + p01, 2))+ 0.5) ;
                
                
                
                
            }
            
            if(faces[i].length == 4){
                int n0 = faces[i][0];
                int n1 = faces[i][1];
                int n2 = faces[i][2];
                int n3 = faces[i][3];
                
                double[] node0 = nodes[n0];
                double[] node1 = nodes[n1];
                double[] node2 = nodes[n2];
                double[] node3 = nodes[n3];
                
                int p00 = (int)(fov * node0[0] / (fov + node0[2]));
                int p01 = (int)(fov * node0[1] / (fov + node0[2]));
                
                int p10 = (int)(fov * node1[0] / (fov + node1[2]));
                int p11 = (int)(fov * node1[1] / (fov + node1[2]));
                
                int p20 = (int)(fov * node2[0] / (fov + node2[2]));
                int p21 = (int)(fov * node2[1] / (fov + node2[2]));
                
                int p30 = (int)(fov * node3[0] / (fov + node3[2]));
                int p31 = (int)(fov * node3[1] / (fov + node3[2]));
                
                
                for (int j = 0; j < (int)p11 - p31; j++) {
                    g.drawLine((int)(p00 + 0.5) + Main.width / 2,     (int)(p01 + 0.5) - j + Main.height / 2 , (int)(p10 + 0.5) + Main.width / 2,    (int)(p11 + 0.5) - j + Main.height / 2);
                }
                
            }
        }

    }
    
    static double mouseXMovedDist(double mouseX, double pMouseX){
        double mouseXDistanceMoved = pMouseX - mouseX;
        return mouseXDistanceMoved;
    }
    
    static double mouseYMovedDist(double mouseY, double pMouseY){
        double mouseYDistanceMoved = pMouseY - mouseY;
        return mouseYDistanceMoved;
    }
    
    public static double random(double min, double max) {
        return min + Math.random() * (max - min);
    }

    static void rotateX(double theta, double[][] nodes){
        double sinTheta = Math.sin(theta);
        double cosTheta = Math.cos(theta);
        for (int i=0; i<nodes.length; i++) {
            double [] node = nodes[i];
            double y = node[1];
            double z = node[2];
            node[1] = y * cosTheta - z * sinTheta;
            node[2] = z * cosTheta + y * sinTheta;
        }
    }
    
    static void rotateY(double theta, double[][] nodes){
        double sinTheta = Math.sin(theta);
        double cosTheta = Math.cos(theta);

        for (int i=0; i<nodes.length; i++) {
            double [] node = nodes[i];
            double x = node[0];
            double z = node[2];
            node[0] = x * cosTheta - z * sinTheta;
            node[2] = z * cosTheta + x * sinTheta;
        }
    }
    
    static void rotateZ(double theta, double[][] nodes){
        double sinTheta = Math.sin(theta);
        double cosTheta = Math.cos(theta);
    
        for (int n=0; n<nodes.length; n++) {
            double[] node = nodes[n];
            double x = node[0];
            double y = node[1];
            node[0] = x * cosTheta - y * sinTheta;
            node[1] = y * cosTheta + x * sinTheta;
        }
    }
    
    static void drawSphere(double[] spherePosition, double[][] sphereNodes, Graphics g){
        int fov = 1920;
        g.setColor(Color.black);
        for (int i = 1; i < sphereNodes.length; i++) {
            double[] node0 = sphereNodes[i];


                int x = (int)(fov * (node0[0] + spherePosition[0]) / (fov + node0[2] + spherePosition[2]));
                int y = (int)(fov * (node0[1] + spherePosition[1]) / (fov + node0[2] + spherePosition[2]));
            
            if(i < sphereNodes.length - 20){
                double[] node1 = sphereNodes[i + 20];
                double[] node2 = sphereNodes[i + 1];
                if((i % 20) + 1== 1 && i != 1){
                   node2 = sphereNodes[i - 19];
                }
                int x2 = (int)(fov * (node1[0] + spherePosition[0]) / (fov + node1[2] + spherePosition[2]));
                int y2 = (int)(fov * (node1[1] + spherePosition[1]) / (fov + node1[2] + spherePosition[2]));
                
                int x3 = (int)(fov * (node2[0] + spherePosition[0]) / (fov + node2[2] + spherePosition[2]));
                int y3 = (int)(fov * (node2[1] + spherePosition[1]) / (fov + node2[2] + spherePosition[2]));
   
                g.drawLine(x + Main.width / 2, y + Main.height / 2, x2 + Main.width / 2, y2 + Main.height / 2 );
                g.drawLine(x + Main.width / 2, y + Main.height / 2, x3 + Main.width / 2, y3 + Main.height / 2 );

            
            }

        }
    }
    
    static double dist1D(double a, double b){
        return Math.abs(a - b);
    }
    
    static double dist3D(double[] sphere1Position, double[] sphere2Position){
        return Math.sqrt(Math.pow((sphere1Position[0] - sphere2Position[0]), 2) + Math.pow((sphere1Position[1] - sphere2Position[1]), 2) + Math.pow((sphere1Position[2] - sphere2Position[2]), 2));
    }
    
    static void checkSphereColision(double[][][] sphereInfo){
        for (int i = 0; i < sphereInfo.length; i++) {
            for (int j = 0; j < i; j++) {
                if(AllClasses.dist3D(new double[] {sphereInfo[i][0][0] + sphereInfo[i][4][0], sphereInfo[i][0][1] + sphereInfo[i][4][1], sphereInfo[i][0][2] + sphereInfo[i][4][2]}, new double[] {sphereInfo[j][0][0] + sphereInfo[j][4][0], sphereInfo[j][0][1] + sphereInfo[j][4][1], sphereInfo[j][0][2] + sphereInfo[j][4][2]}) < (sphereInfo[i][1][0] + sphereInfo[j][1][0])){
                    SphereColishion(sphereInfo[i], sphereInfo[j]);
                }
            }
        }
    }
    
    static void moveCamera(int moveX, int moveY, int moveZ, double[][]sphereDistanceMoved){
        for (int i = 0; i < sphereDistanceMoved.length; i++) {
            sphereDistanceMoved[i][0] += moveX;
            sphereDistanceMoved[i][1] += moveY;
            sphereDistanceMoved[i][2] += moveZ;
        }
    }
    
    static void SphereColishion(double[][] sphere1, double[][]sphere2){
        
    }
    
    static void addSpeedToSphere(double[][][] sphereInfo){
        
    }
    
    static void doASDFSPACESHIFTPressed(double[][] sphereDistanceMoved, double[][] screenDistanceMoved){
        if(MainPanel.forwardPressed){
            AllClasses.moveCamera(0,0,-1,sphereDistanceMoved);
            AllClasses.moveCamera(0,0,-1,screenDistanceMoved);
        }
        if(MainPanel.rightPressed){
            AllClasses.moveCamera(-1,0,0,sphereDistanceMoved);
            AllClasses.moveCamera(-1,0,0,screenDistanceMoved);
        }
        if(MainPanel.backwardPressed){
            AllClasses.moveCamera(0,0,1,sphereDistanceMoved);
            AllClasses.moveCamera(0,0,1,screenDistanceMoved);
        }
        if(MainPanel.leftPressed){
            AllClasses.moveCamera(1,0,0,sphereDistanceMoved);
            AllClasses.moveCamera(1,0,0,screenDistanceMoved);
        }
        if(MainPanel.upPressed){
            AllClasses.moveCamera(0,1,0,sphereDistanceMoved);
            AllClasses.moveCamera(0,1,0,screenDistanceMoved);
        }
        if(MainPanel.downPressed){
            AllClasses.moveCamera(0,-1,0,sphereDistanceMoved);
            AllClasses.moveCamera(0,-1,0,screenDistanceMoved);
        }
    }
    

    static void groundColission(double[][][] sphereInfo, double[][] screenDistanceMoved){
        for (int i = 0; i < sphereInfo.length; i++) {
            if(dist1D(sphereInfo[i][0][1] + sphereInfo[i][4][1], screenDistanceMoved[0][1] + 300) < sphereInfo[i][1][0]){
                sphereInfo[i][3][1] = -sphereInfo[i][3][1];
            }
        }
    }
    
    static void addGravity(double[][] sphereInfo){
        addForceToSPhere(sphereInfo, new double[]{0,9.81/1000 * sphereInfo[5][0],0});
    }
    
    static void checkKeyPressedForMovement(KeyEvent e){
        if(e.getKeyCode() == KeyEvent.VK_W){
            MainPanel.forwardPressed = true;
        }
        if(e.getKeyCode() == KeyEvent.VK_D){
            MainPanel.rightPressed = true;
        }
        if(e.getKeyCode() == KeyEvent.VK_S){
            MainPanel.backwardPressed = true;
        }
        if(e.getKeyCode() == KeyEvent.VK_A){
            MainPanel.leftPressed = true;
        }
        if(e.getKeyCode() == KeyEvent.VK_SPACE){
            MainPanel.upPressed = true;
        }
        if(e.getKeyCode() == KeyEvent.VK_SHIFT){
            MainPanel.downPressed = true;
        }
    }
    
    static void checkKeyReleasedForMovement(KeyEvent e){
        if(e.getKeyCode() == KeyEvent.VK_W){
            MainPanel.forwardPressed = false;
        }
        if(e.getKeyCode() == KeyEvent.VK_D){
            MainPanel.rightPressed = false;
        }
        if(e.getKeyCode() == KeyEvent.VK_S){
            MainPanel.backwardPressed = false;
        }
        if(e.getKeyCode() == KeyEvent.VK_A){
            MainPanel.leftPressed = false;
        }
        if(e.getKeyCode() == KeyEvent.VK_SPACE){
            MainPanel.upPressed = false;
        }
        if(e.getKeyCode() == KeyEvent.VK_SHIFT){
            MainPanel.downPressed = false;
        }
    }
    
    static void addForceToSPhere(double[][] sphereInfo, double[] addedForce){
        sphereInfo[2][0] += addedForce[0] / sphereInfo[5][0];
        sphereInfo[2][1] += addedForce[1] / sphereInfo[5][0];
        sphereInfo[2][2] += addedForce[2] / sphereInfo[5][0];
    }
    
    static void accelerateSphere(double[][] sphereInfo){
        sphereInfo[3][0] += sphereInfo[2][0];
        sphereInfo[3][1] += sphereInfo[2][1];
        sphereInfo[3][2] += sphereInfo[2][2];
    }
    
    static void moveSphere(double[][] sphereInfo){
        sphereInfo[4][0] += sphereInfo[3][0];
        sphereInfo[4][1] += sphereInfo[3][1];
        sphereInfo[4][2] += sphereInfo[3][2];
    }
    
    static void addSpringForce(double[][] sphere1, double[][] sphere2,  double springConstant, double friction, double springLength){
        double yxv = Math.atan2(sphere2[0][1] - sphere1[0][1], sphere2[0][0]-sphere1[0][0]);
        double zyv = Math.atan2(sphere2[0][2] - sphere1[0][2], sphere2[0][1]-sphere1[0][1]);
        double distanceBetweenSpheresX = (sphere2[0][0]) - (sphere1[0][0]);
        double distanceBetweenSpheresY = (sphere2[0][1]) - (sphere1[0][1]);
        double distanceBetweenSpheresZ = (sphere2[0][2]) - (sphere1[0][2]);
        
        
        
        addForceToSPhere(sphere1, new double[]{springConstant *  distanceBetweenSpheresX / 1000, springConstant *  distanceBetweenSpheresY / 1000, springConstant *  distanceBetweenSpheresZ / 1000});
        addForceToSPhere(sphere2, new double[]{springConstant * -distanceBetweenSpheresX / 1000, springConstant * -distanceBetweenSpheresY / 1000, springConstant * -distanceBetweenSpheresZ / 1000});
        
    }
    
    static void addStuckSpringForce(double[][] sphere1, double[] StuckPosition,  double springConstant, double friction, double springLength){
        
        double yxv = Math.atan2(sphere1[0][1] - StuckPosition[1], StuckPosition[0]-sphere1[0][0]);
        double zyv = Math.atan2(sphere1[0][2] - StuckPosition[2], StuckPosition[1]-sphere1[0][1]);
        double distanceBetweenSpheresX = (StuckPosition[0]) - (sphere1[0][0]);
        double distanceBetweenSpheresY = (StuckPosition[1]) - (sphere1[0][1]);
        double distanceBetweenSpheresZ = (StuckPosition[2]) - (sphere1[0][2]);
//        double distanceBetweenSpheresX = (StuckPosition[0]) - (sphere1[0][0]);
//        double distanceBetweenSpheresY = (StuckPosition[1]) - (sphere1[0][1]);
//        double distanceBetweenSpheresZ = (StuckPosition[2]) - (sphere1[0][2]);
        
        addForceToSPhere(sphere1, new double[]{springConstant *  distanceBetweenSpheresX / 1000, springConstant *  distanceBetweenSpheresY / 1000, springConstant *  distanceBetweenSpheresZ / 1000});
    }
}

////////////////////////////////////////////////////////////////////////////////////////////////////////////

Main

package pkg3dstuff;

import java.awt.*;
import javax.swing.JPanel;

public class Main extends javax.swing.JFrame {
    
    Dimension screenSize = Toolkit.getDefaultToolkit().getScreenSize();
    
    static int height = Toolkit.getDefaultToolkit().getScreenSize().height;
    static int width = Toolkit.getDefaultToolkit().getScreenSize().width;
    
    public Main() {
        
        

        

        setTitle("3D stuff");
        setSize(width, height);
        
        JPanel mainPanel = new JPanel();
        mainPanel.setLayout(new BorderLayout());
        
        setContentPane(mainPanel);
        
        mainPanel.add(new MainPanel(), BorderLayout.CENTER);

        
        setDefaultCloseOperation(EXIT_ON_CLOSE);
        setVisible(true);
        
    }
    
    public static void main(String[] args) {
        new Main();
    }

}


////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////

Object



/*
 * To change this license header, choose License Headers in Project Properties.
 * To change this template file, choose Tools | Templates
 * and open the template in the editor.
 */
package pkg3dstuff;

import java.awt.Color;
import java.awt.Graphics;
import java.awt.List;
import java.util.ArrayList;




/**
 *
 * @author joagra458
 */
public class Object {
    static void Object(double[][] objectPosition, double[][] nodes, int[][] edges, int[][] faces, double mouseXMovedDist,double mouseYMovedDist, Color[] colors, Graphics g){
        
//        AllClasses.rotateX(mouseXMovedDist / 360 * 3  , objectPosition);
//        AllClasses.rotateY(mouseYMovedDist / 360 * 3 , objectPosition);
        AllClasses.rotateX(mouseXMovedDist / 360 * 3  , nodes);
        AllClasses.rotateY(mouseYMovedDist / 360 * 3 , nodes);
        for(int i = 0; i < edges.length; i ++){
            colors = AllClasses.addColors(colors, new Color(0,0,0));
        }
        
        AllClasses.drawEdges(objectPosition[0][0], objectPosition[0][1], objectPosition[0][2], edges, nodes, g, colors);
    }
    
    static double[][] CreateSphere(int radius, double[][] sphereNodes){
        int asd = 10;
        for (double i = 0; i <= radius*2; i+= radius/asd) {
            double r2 = Math.sqrt(8*radius*i - 4*Math.pow(i, 2)) / 2;
                for (double v = 0; v < 2*Math.PI; v+= Math.PI / asd) {
                    sphereNodes = AllClasses.addDoubleArray(sphereNodes, new double[] {(Math.cos(v))  * r2 , i - radius, (Math.sin(v)) * r2});
                }
        }
        return sphereNodes;
    }
    
    
    static void Sphere(double[][] spherePosition, double[] distanceMoved, double[][] sphereNodes, double[] objectRotation, double mouseXMovedDist,double mouseYMovedDist, Color[] colors, Graphics g){

        spherePosition[0][0] += distanceMoved[0];
        spherePosition[0][1] += distanceMoved[1];
        spherePosition[0][2] += distanceMoved[2];

        AllClasses.rotateX(mouseXMovedDist / 360 * 3, spherePosition);
        AllClasses.rotateY(mouseYMovedDist / 360 * 3, spherePosition);

        AllClasses.rotateX((objectRotation[0] + mouseXMovedDist) / 360 * 3, sphereNodes);
        AllClasses.rotateY((objectRotation[1] + mouseYMovedDist) / 360 * 3, sphereNodes);
        AllClasses.rotateZ(objectRotation[2], sphereNodes);

        AllClasses.drawSphere(spherePosition[0], sphereNodes, g);
        
        spherePosition[0][0] -= distanceMoved[0];
        spherePosition[0][1] -= distanceMoved[1];
        spherePosition[0][2] -= distanceMoved[2];
    }
    
    static void Spring(double[][] sphere1, double[][] sphere2, double springConstant, double friction, double springLength, double mouseXMovedDist,double mouseYMovedDist, Graphics g){
        
        sphere1[0][0] += sphere1[4][0];
        sphere1[0][1] += sphere1[4][1];
        sphere1[0][2] += sphere1[4][2];
        
        sphere2[0][0] += sphere2[4][0] ;
        sphere2[0][1] += sphere2[4][1];
        sphere2[0][2] += sphere2[4][2];
        
        double[][] Position = {new double[]{sphere1[0][0], sphere1[0][1], sphere1[0][2]}, new double[]{sphere2[0][0], sphere2[0][1], sphere2[0][2]}};
        
        AllClasses.addSpringForce(sphere1, sphere2, springConstant, friction, springLength);
        
        AllClasses.rotateX(mouseXMovedDist / 360 * 3, Position);
        AllClasses.rotateY(mouseYMovedDist / 360 * 3, Position);
        
        
        AllClasses.drawSprings(Position[0], Position[1], g);
        
        
        sphere2[0][0] -= sphere2[4][0];
        sphere2[0][1] -= sphere2[4][1];
        sphere2[0][2] -= sphere2[4][2];
        
        sphere1[0][0] -= sphere1[4][0];
        sphere1[0][1] -= sphere1[4][1];
        sphere1[0][2] -= sphere1[4][2];
    }
    
    static void StuckSpring(double[][] sphere, double[] springPosition, double springConstant, double friction, double springLength, double mouseXMovedDist,double mouseYMovedDist, Graphics g){
        sphere[0][0] += sphere[4][0] ;
        sphere[0][1] += sphere[4][1];
        sphere[0][2] += sphere[4][2];
        
        double[][] Position = {new double[]{sphere[0][0], sphere[0][1], sphere[0][2]}, springPosition};
        
        AllClasses.addStuckSpringForce(sphere, springPosition, springConstant, friction, springLength);
        
        AllClasses.rotateX(mouseXMovedDist / 360 * 3, Position);
        AllClasses.rotateY(mouseYMovedDist / 360 * 3, Position);
        
        
        AllClasses.drawSprings(Position[0], springPosition, g);
        
        
        sphere[0][0] -= sphere[4][0] ;
        sphere[0][1] -= sphere[4][1];
        sphere[0][2] -= sphere[4][2];
    }
}


//////////////////////////////////////////////////////////////////////////////////////////////////////////////