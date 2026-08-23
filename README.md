# Practice (DSA implementation)


public class Main
{
	public static void main(String[] args) {
		
		
		Node a = new Node(10);
		Node b = new Node(200);
		Node c = new Node(39);
		Node d = new Node(488);
		Node e = new Node(5);
		Node f = new Node(6);
		
		a.left =b ; a.right = c;
		b.left = d; b.right = e;
		c.right = f;
		
// 		System.out.println(sum(a));
		
// 		System.out.println(product(a));
		
// 		System.out.println(max(a));
		
// 		System.out.println(min(a));
		
// 		System.out.println(size(a));
// 		System.out.println(levels(a));

        System.out.println(height(a));
		
	}
	
	public static int sum(Node root) {
	    if(root == null ) return 0;
	    
	    return root.val + sum(root.right) + sum(root.left);
	}
	
	public static int product(Node root) {
	    if(root == null ) return 1;
	    if(root.val == 0) root.val = 1;
	    
	    return root.val * product(root.left) * product(root.right) ;
	}
	
	public static int max(Node root) {
	    if(root == null ) return 0;
	    
	    return Math.max(root.val,Math.max(max(root.left),max(root.right)));
	}
	
	public static int min(Node root) {
	    if(root == null ) return Integer.MAX_VALUE;
	    
	    return Math.min(root.val,Math.min(min(root.left),min(root.right)));
	}
	
	public static int size(Node root) {
	    if(root == null) return 0;
	    
	    return 1 + size(root.left) +size(root.right);
	}
	
	public static int levels(Node root) {
	    if(root == null) return 0;
	    
	    return 1 + Math.max(levels(root.left),levels(root.right));
	}
	
	public static int height(Node root) {
	    if(root == null) return 0;
	    
	    return  levels(root) - 1 ;
	}
}

class Node {
    int val;
    Node left;
    Node right;
    
    Node(int val) {
        this.val = val;
    }
}
