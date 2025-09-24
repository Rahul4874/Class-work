# Class-work
class Node {
    int data;
    Node next;

    Node(int data) {
        this.data = data;
        this.next = null;
    }
}

class LinkedList {
    Node head;

    // Insert at end
    public void insertAtEnd(int data) {
        Node newNode = new Node(data);
        if (head == null) {
            head = newNode;
            return;
        }
        Node temp = head;
        while (temp.next != null) {
            temp = temp.next;
        }
        temp.next = newNode;
    }

    // Insert x after nth element (1-based index)
    public void insertAfterNth(int n, int x) {
        Node newNode = new Node(x);
        Node temp = head;
        int count = 1;

        while (temp != null && count < n) {
            temp = temp.next;
            count++;
        }

        if (temp == null) {
            System.out.println("Position out of range!");
            return;
        }

        newNode.next = temp.next;
        temp.next = newNode;
    }

    // Remove nth node from end
    public void removeNthFromEnd(int n) {
        Node dummy = new Node(0);
        dummy.next = head;
        Node first = dummy;
        Node second = dummy;

        // Move first n+1 steps
        for (int i = 0; i <= n; i++) {
            if (first == null) return; // if n > length
            first = first.next;
        }

        // Move both until first reaches end
        while (first != null) {
            first = first.next;
            second = second.next;
        }

        // Delete node
        second.next = second.next.next;
        head = dummy.next;
    }

    // Print linked list
    public void printList() {
        Node temp = head;
        while (temp != null) {
            System.out.print(temp.data + " -> ");
            temp = temp.next;
        }
        System.out.println("null");
    }
}

public class Main {
    public static void main(String[] args) {
        LinkedList list = new LinkedList();

        // Step 1: Create Linked List 1->2->3->4->null
        list.insertAtEnd(1);
        list.insertAtEnd(2);
        list.insertAtEnd(3);
        list.insertAtEnd(4);
        System.out.print("Initial List: ");
        list.printList();

        // Step 2: Insert x=5 after 3rd element
        list.insertAfterNth(3, 5);
        System.out.print("After inserting 5 after 3rd element: ");
        list.printList();

        // Step 3: Insert x=5 at the end
        list.insertAtEnd(5);
        System.out.print("After inserting 5 at the end: ");
        list.printList();

        // Step 4: Remove 2nd element from end
        list.removeNthFromEnd(2);
        System.out.print("After removing 2nd element from end: ");
        list.printList();
    }
}
