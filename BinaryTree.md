Create a file named:
BinaryTree.md
Then paste this inside it:
# Binary Tree in Java 

## Introduction
A Binary Tree is a non-linear data structure where each node contains:
- Data
- Left child
- Right child

This program creates a Binary Tree dynamically using recursion and user input.

---

# Java Implementation

```java
import java.util.Scanner;

class BinaryTree {

    private Node root;

    public BinaryTree() {

    }

    // Node class
    private static class Node {
        int value;
        Node left;
        Node right;

        public Node(int value) {
            this.value = value;
        }
    }

    // Insert elements
    public void populate(Scanner scanner) {
        System.out.println("Enter the root node:");
        int value = scanner.nextInt();
        root = new Node(value);

        populate(scanner, root);
    }

    // Recursive method to populate tree
    private void populate(Scanner scanner, Node node) {

        System.out.println("Do you want to enter left of " + node.value + " ? (true/false)");
        boolean left = scanner.nextBoolean();

        if (left) {
            System.out.println("Enter the value of the left of " + node.value);
            int value = scanner.nextInt();

            node.left = new Node(value);

            populate(scanner, node.left);
        }

        System.out.println("Do you want to enter right of " + node.value + " ? (true/false)");
        boolean right = scanner.nextBoolean();

        if (right) {
            System.out.println("Enter the value of the right of " + node.value);
            int value = scanner.nextInt();

            node.right = new Node(value);

            populate(scanner, node.right);
        }
    }

    // Display tree
    public void display() {
        display(this.root, "");
    }

    private void display(Node node, String indent) {

        if (node == null) {
            return;
        }

        System.out.println(indent + node.value);

        display(node.left, indent + "\t");
        display(node.right, indent + "\t");
    }

    // Main method
    public static void main(String[] args) {

        Scanner scanner = new Scanner(System.in);

        BinaryTree tree = new BinaryTree();

        tree.populate(scanner);

        System.out.println("\nBinary Tree:");
        tree.display();

        scanner.close();
    }
}
```

---

# Concepts Used
- Binary Tree
- Recursion
- Nested Class
- DFS Traversal
- Dynamic Memory Allocation

---

# Time Complexity

| Operation | Complexity |
|-----------|------------|
| Insert | O(n) |
| Display | O(n) |

---

# Sample Input
 dynamically using recursion and user input.

---

# Java Implementation

```java
import java.util.Scanner;

class BinaryTree {

    private Node root;

    public BinaryTree() {

    }

    /
---

# Output
amed:
BinaryTree.md
Then past
---

# Trainer Notes
This program is useful for understanding:
- Recursive Tree Creation
- Parent Child Relationship
- Binary Tree Traversal
- Tree Visualization

---

# Main Class
import java.util.Scanner;

public class Main {
    public static void main(String[] args) {

        Scanner scanner = new Scanner(System.in);

        BinaryTree tree = new BinaryTree();

        tree.populate(scanner);

        tree.display();

        scanner.close();
    }
}
---

# Explanation

## Scanner Class
Used to take user input from keyboard.

## BinaryTree Object
BinaryTree tree = new BinaryTree();
Creates object of BinaryTree class.

## populate()
tree.populate(scanner);
Used to insert nodes dynamically into the tree.

## display()
tree.display();
Displays the Binary Tree structure.

---