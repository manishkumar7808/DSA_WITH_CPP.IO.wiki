//                                                       ************TREE ************
//           ************BINARY TREE************



#include <iostream>
#include <queue>
using namespace std;

class node {
public:
    int data;
    node* left;
    node* right;

    node(int d) {
        this->data = d;
        this->left = NULL;
        this->right = NULL;
    }
};

// Function to build a binary tree
node* buildTree() {
    int data;
    cout << "Enter the data: " << endl;
    cin >> data;
    if (data == -1) {
        return NULL;
    }

    node* root = new node(data);

    cout << "Enter data for the left subtree of " << data << ": " << endl;
    root->left = buildTree();

    cout << "Enter data for the right subtree of " << data << ": " <<endl;
    root->right = buildTree();

    return root;
}

// Function to perform a level-order traversal

void levelOrderTraversal(node* root) {
    if (root == NULL) {
        return;
    }

    queue<node*> q;
    q.push(root);
    

    while (!q.empty()) {
        node* temp = q.front();
        q.pop();
        
       
		
			 cout << temp->data << " ";
		  if (temp->left) {
            q.push(temp->left);
        }
        if (temp->right) {
            q.push(temp->right);	
		

        }
    }
}

//                **********INORDER IN TREE **********

void inorder (node* root){
	// base case
	if(root == NULL){
		return ;
	}
	inorder(root ->left);
	cout << root -> data << " ";
	inorder (root -> right);
}

//              ************ PREORDER IN TREE************ 

void preorder (node* root){
	// base case
	if(root == NULL){
		return ;
	}

	cout << root -> data << " ";
	preorder(root -> left);
	preorder(root -> right);
}

//              ************POSTORDER IN TREE************ 

void postorder (node* root){
	// base case
	if(root == NULL){
		return ;
	}


	postorder(root -> left);
	postorder(root -> right);
	cout << root -> data << " ";
}

int main() {
    node* root = NULL;

    // Create a tree
    root = buildTree();

    // Level order traversal
    cout << "Level Order Traversal: ";
    levelOrderTraversal(root);

    cout << endl <<  " inorder traversal is";
    inorder ( root);
    
    
     cout << endl <<  " preorder traversal is";
     preorder ( root);
     
     
     cout <<  endl << " postorder traversal is";
     postorder ( root);
    
    return 0;
}


   **********OUTPUT:**********

Enter the data:
1 3 7 -1 -1 11 -1 -1 5 17 -1 -1 -1
Enter data for the left subtree of 1:
Enter the data:
Enter data for the left subtree of 3:
Enter the data:
Enter data for the left subtree of 7:
Enter the data:
Enter data for the right subtree of 7:
Enter the data:
Enter data for the right subtree of 3:
Enter the data:
Enter data for the left subtree of 11:
Enter the data:
Enter data for the right subtree of 11:
Enter the data:
Enter data for the right subtree of 1:
Enter the data:
Enter data for the left subtree of 5:
Enter the data:
Enter data for the left subtree of 17:
Enter the data:
Enter data for the right subtree of 17:
Enter the data:
Enter data for the right subtree of 5:
Enter the data:
Level Order Traversal: 1 3 5 7 11 17
// output of INORDER, PREORDER and POSTORDER in tree 

 inorder traversal is 7 3 11 1 17 5
 preorder traversal is 1 3 7 11 5 17
 postorder traversal is 7 11 3 17 5 1
