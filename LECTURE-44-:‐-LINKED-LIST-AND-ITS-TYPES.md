//                    ******LINKED LIST AND ITS TYPES******

// How to create the node 

#include<iostream>
using namespace std;

class Node{
	
	public:
		int data;
		Node*next;
		
	// constructer in linked list	
		
		Node(int data){
			this -> data = data;
			this -> next = NULL;
			
		}
};
int main (){
	
	Node*node1 = new Node(10);
	cout<< node1 -> data << endl;
	cout<< node1 -> next << endl;
	
	return 0;
}

// output
//10
//0


// LEFT AUR RIGHT  SIDE ME NODE KO ADD KRNE KE LIYE 
// IN INSERTION

#include<iostream>
using namespace std;

class Node{
	public:
		int data;
		Node* next;
		
		Node(int data){
			this->data = data;
			this->next = NULL;
		}
};

void insertAtHead(Node* &Head, int d){
	
	// new node create
	Node*temp = new Node(d);
	temp -> next = Head;
	Head = temp;
}

void  insertAtTail(Node * & Tail, int  d){
	// new node create
	Node*temp = new Node(d);
	Tail -> next = temp;
	Tail = Tail->next;
}

void print(Node* &Head){
	Node* temp = Head;
	
	while(temp != NULL){
		cout<< temp -> data << " ";
		temp = temp -> next;  
	}
	cout << endl;
}

int main(){
	
	// create a new node
	
	Node* node1 = new Node(10);
//	cout<< node1 -> data << endl;
//	cout<< node1 -> next << endl;
	
	// head pointed to node1
	
	Node* head = node1;
	Node* tail = node1;
	print(head);
	
	insertAtTail(tail , 12);
	print(head);
	
	insertAtTail(tail ,15);	
	print(head);
	
	insertAtTail(tail ,20);
	print(head);
	
	// FOR LEFT SIDE NODE PRINT 
	/*
	insertAtHead(head ,12);
	print(head);
	
	insertAtHead(head ,15);	
	print(head);
	
	insertAtHead(head ,20);
	print(head); 
	
	return 0;
	
}

// output
10  // first node
12 10 // add one node 12
15 12 10 // add one node 15
20 15 12 10 // add one node 20
// left side node add ho rha hai. 
// MEANS	
//10 12 15 20 ME PEHLE 20 15 12 10 ho rha hai


// RIGHT SIDE  ME NODE KO ADD KRNE KE LIYE
10
10 12
10 12 15
10 12 15 20

	

//                     **** DOUBLUY LINKED LIST****

#include<iostream>
using namespace std;

class Node {
	public:
		int data;
		Node* prev;
		Node* next;
		
		// constructor
		Node(int d){
			this->data = d;
			this-> prev = NULL;
			this-> next = NULL;
		}
		
};

// traversing a linked list
void print(Node*head){
	Node*temp = head;
	
	while(temp !=NULL){
		cout << temp -> data <<" ";
		temp =temp -> next;
	}
	cout << endl;
}

// give the lenggth of linked list
int getlength(Node*head){
	int len = 0;
	Node* temp = head;
		while(temp !=NULL){
			len++;
		
		temp =temp -> next;
	}
       return len;
	}
	//                **** [INSERTION]****
	 
	//INSERT A HEAD IN LINKED LIST
	
	void insertAtHead(Node* & head, int  d){
		Node* temp = new Node(d);
		temp->next = head;
		head -> prev = temp;
		head = temp;
	}
	
	// [INSERTION] INSSERT A TAIL IN LINKED LIST

	void insertAtTail(Node* & tail, int d){
		Node* temp = new Node(d);
		tail-> next = temp;
		temp-> prev= tail;
		tail = temp;
	}
	
	// INSERT AT ANY POSITION

	void insertAtPosition(Node*&tail, Node*&head, int position,int d){
		
		// insert at  start
		if(position == 1){
			insertAtHead(head,d);
			return ;
		}
		
		Node* temp = head;
		int cnt = 1;
		 
		while(cnt < position-1){
			temp = temp-> next;
			cnt++;
		}
		
		// insertion at last position
		if(temp-> next == NULL){
			insertAtTail(tail,d);
			return;
		}
	
	
	// inserting at middle position
	Node* nodeToInsert = new Node(d);
	nodeToInsert -> next=temp->next;
	temp-> next -> prev= nodeToInsert;
	temp-> next = nodeToInsert;
	nodeToInsert-> prev = temp;
	}
	
int main(){
	Node* node1 =new Node(10);
	Node* head = node1;
	Node* tail = node1;
	
	// print  insert a head 
	
	print(head);
	cout<< getlength(head)<< endl;
	
	insertAtHead(head,11);
	print(head);
	
	insertAtHead(head,12);
	print(head);
	
	insertAtHead(head,13);
	print(head);
	
	// print insert a tail 
	
	insertAtTail(tail,25);
	print(head);
	
	insertAtTail(tail,30);
	print(head);\
	
	insertAtTail(tail,35);
	print(head);
	
	insertAtPosition(tail,head,2,100);
	print(head);
	
	insertAtPosition(tail,head,1,101);
	print(head);
	
	insertAtPosition(tail,head,9,101);
	print(head);
	
	return 0;
}


//output

10 // traversing a linked list
1  // length of linked list

// Insert head in doubly linked list

11 10
12 11 10
13 12 11 10

//Insert tail in  doubly linked list

11 10
12 11 10
13 12 11 10
13 12 11 10 25
13 12 11 10 25 30
13 12 11 10 25 30 35

// Insert at any position

13 100 12 11 10 25 30 35 // at 2nd position
101 13 100 12 11 10 25 30 35// at 1st position
101 13 100 12 11 10 25 30 101 35// at 9th position

//         [DELETION]

#include<iostream>
using namespace std;

class Node {
	public:
		int data;
		Node* prev;
		Node* next;
		
		// constructor
		Node(int d){
			this->data = d;
			this-> prev = NULL;
			this-> next = NULL;
		}
		~Node(){
			int val =  this -> data;
			if(next != NULL){
				delete next;
				next = NULL;
			}
			cout << " memeory free for node with data"<< val << endl;
			
		}
		
};

// traversing a linked list
void print(Node*head){
	Node*temp = head;
	
	while(temp !=NULL){
		cout << temp -> data <<" ";
		temp =temp -> next;
	}
	cout << endl;
}

// give the lenggth of linked list
int getlength(Node*head){
	int len = 0;
	Node* temp = head;
		while(temp !=NULL){
			len++;
		
		temp =temp -> next;
	}
       return len;
	}
	//                **** [INSERTION]****
	 
	//INSERT A HEAD IN LINKED LIST
	
	void insertAtHead(Node* & head, int  d){
		Node* temp = new Node(d);
		temp->next = head;
		head -> prev = temp;
		head = temp;
	}
	
	// [INSERTION] INSSERT A TAIL IN LINKED LIST
	void insertAtTail(Node* & tail, int d){
		Node* temp = new Node(d);
		tail-> next = temp;
		temp-> prev= tail;
		tail = temp;
	}
	
	// ****INSERT AT ANY POSITION****

	void insertAtPosition(Node*&tail, Node*&head, int position,int d){
		
		// insert at  start
		if(position == 1){
			insertAtHead(head,d);
			return ;
		}
		
		Node* temp = head;
		int cnt = 1;
		 
		while(cnt < position-1){
			temp = temp-> next;
			cnt++;
		}
		
		// insertion at last position
		if(temp-> next == NULL){
			insertAtTail(tail,d);
			return;
		}
	
	
	// inserting at middle position
	Node* nodeToInsert = new Node(d);
	nodeToInsert -> next=temp->next;
	temp-> next -> prev= nodeToInsert;
	temp-> next = nodeToInsert;
	nodeToInsert-> prev = temp;
	}
	
	//                           ****** DELETION******

	void deleteNode(int position, Node* &head){
	// deleting first or start node
	if(position == 1){
		Node*temp = head;
		temp -> next -> prev=NULL;
		head=temp->next;
		temp-> next = NULL;
		delete temp;
	}
	else
	{
		// deleting any middle node or last node
		Node*curr = head;
		Node*prev = NULL;
		
		int cnt = 1;
		while(cnt < position){
			prev = curr = head;
			curr = curr -> next;
			cnt++;
		}
		
		curr -> prev = NULL;
		prev-> next = curr -> next;
		curr -> next = NULL;
	
		delete curr;
	}
}

int main(){
	Node* node1 =new Node(10);
	Node* head = node1;
	Node* tail = node1;
	
	// print  insert a head 
	
	print(head);
	cout<< getlength(head)<< endl;
	
	insertAtHead(head,11);
	print(head);
	cout << "head " << head->data << endl;
	cout << "tail " << tail->data << endl;
	
	insertAtHead(head,12);
	print(head);
	cout << "head " << head->data << endl;
	cout << "tail " << tail->data << endl;
	
	insertAtHead(head,13);
	print(head);
	cout << "head " << head->data << endl;
	cout << "tail " << tail->data << endl;
	
	// print insert a tail 
	
	insertAtTail(tail,25);
	print(head);
	cout << "head " << head->data << endl;
	cout << "tail " << tail->data << endl;
	
	insertAtTail(tail,30);
	print(head);
	cout << "head " << head->data << endl;
	cout << "tail " << tail->data << endl;
	
	insertAtTail(tail,35);
	print(head);
	cout << "head " << head->data << endl;
	cout << "tail " << tail->data << endl;
	
	
	insertAtPosition(tail,head,2,100);
	print(head);
	cout << "head " << head->data << endl;
	cout << "tail " << tail->data << endl;
	
	insertAtPosition(tail,head,1,101);
	print(head);
	cout << "head " << head->data << endl;
	cout << "tail " << tail->data << endl;
	
	insertAtPosition(tail,head,9,101);
	print(head);
	cout << "head " << head->data << endl;
	cout << "tail " << tail->data << endl;
	
	deleteNode(1, head);
	print(head);
	
	deleteNode(5, head);
	print(head);
	
	cout << "head " << head->data << endl;
	cout << "tail " << tail->data << endl;
	
	return 0;
}

 // output

tail 10
13 12 11 10
head 13
tail 10
13 12 11 10 25
head 13
tail 25
13 12 11 10 25 30
head 13
tail 30
13 12 11 10 25 30 35
head 13
tail 35
13 100 12 11 10 25 30 35
head 13
tail 35
101 13 100 12 11 10 25 30 35
head 101
tail 35
101 13 100 12 11 10 25 30 101 35
head 101
tail 35
// memeory free for node with data 101
13 100 12 11 10 25 30 101 35
head 13
tail 35
 //memeory free for node with data 100
13 12 11 10 25 30 101 35
head 13
tail 15

//                      ****** CIRCULAR LINKED LIST******

#include <iostream>
using namespace std;

class Node {
	public:
		int data;
		Node* prev;
		Node* next;


// constructor
Node(int d){
	this -> data = d;
	this-> next = NULL;
}

~Node(){
	int value = this-> data;
	if(this-> next != NULL){
		delete next;
		next = NULL;
	}

cout<<" meemory is free for  node with data"<< value<< endl;
   
}
};
//    ******INSERTION IN CIRCULAR LINKED LIST******

void insertNode(Node*& tail,int  element, int d){
	// assuming that the element is present in the list
	
	// empty list
	if(tail == NULL){
		Node* newNode = new Node(d);
		tail = newNode ;
		newNode -> next = newNode;
	}
	else{
		
		// non empty list
		// assumming that the element present in the list
		
		Node* curr = tail;
		while(curr-> data !=element){
			curr = curr-> next;
		}
		// element found-> curr is representing element wala node
		
		Node* temp = new Node(d);
		temp-> next = curr-> next;
		curr-> next = temp;
		
	}
};
void print(Node* tail){
	
	
	Node* temp =  tail;
	
	do {
		cout<< tail -> data <<" ";
		tail = tail -> next;
	}while( tail != temp);
	
cout << endl;
}

//  ******DELETION IN CIRCULAR LINKED LIST******

void deleteNode(Node* &tail, int  value){

// EMPTY LIST

if(tail == NULL){
	cout << " List is empty, please check again"<< endl;
	
	
}
else{
	// non empty 
	
	// assuming that "value" is present in the linked list
	Node* prev = tail;
	Node* curr = prev -> next;
	
	while(curr -> data != value){
		prev = curr;
		curr = curr-> next;
		
	}
	
	prev -> next = curr-> next;
	if(tail == curr){
		tail = prev;
	}
	curr-> next = NULL;
	delete curr;
}

return;
}

	int main(){
		
		Node*tail =NULL;
		// empty list me insert krna hai
		insertNode(tail,5,3);
		print(tail);
		
		insertNode(tail,3,5);
		print(tail);
		
		insertNode(tail,5,7);
		print(tail);
		
		insertNode(tail,7,8);
		print(tail);
		
		insertNode(tail,5,6);
		print(tail);
		
		insertNode(tail,3,4);
		print(tail);
		
		deleteNode(tail,3);
		print(tail);
		
		deleteNode(tail,10);
		print(tail);
		
		deleteNode(tail,5);
		print(tail);
		
		return 0;
		}
		
// output

// output of insertion code

//3
//3 5
//3 5 7
//3 5 7 8	
//3 5 6 7 8
//3 4 5 6 7 8

// output of  delete code 

meemory is free for  node with data3
8 4 5 6 7 // circular way me print ho rha hai.
meemory is free for  node with data 3
8 4 5 6 7	
 meemory is free for  node with data3
8 4 5 6 7