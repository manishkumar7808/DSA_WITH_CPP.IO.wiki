	                    **********QUEUE**********
//     ****STL queue****

#include<iostream>
#include<queue>
using namespace std;

int main(){
	
	// create queue
	queue<int> q;
	
	q.push(11);
	cout<<" front of queue is:"<< q.front()<< endl;
	
	q.push(13);
	cout<<" front of queue is:"<< q.front()<< endl;
	
	q.push(15);
	cout<<" front of queue is:"<< q.front()<< endl;
	
	q.push(17);
	cout<<" front of queue is:"<< q.front()<< endl;
	
	cout<<" size of queue is:"<< q.size()<<endl;
	
	q.pop();
		cout<<" size of queue is:"<< q.size()<<endl;
	
	cout<<" size of queue is:"<< q.size()<<endl;
	if(q.empty()) {
		cout<<" queue is empty"<< endl;
	}
	else{
		cout<<"queue is not empty"<< endl;
	}
	return 0;
}

// output

 front of queue is:11
 front of queue is:11
 front of queue is:11
 front of queue is:11
 size of queue is:4
 size of queue is:3
 size of queue is:3
 queue is not empty
*/


//                         ******DQUEUE******

#include<iostream>
#include<queue>
using namespace std;

int main(){
	
	deque<int>d;
	
	d.push_front(12);
	d.push_back(14);
	
	cout<< d.front()<< endl;
	cout<< d.back()<< endl;
	
	d.pop_front();
	
	cout<< d.front()<< endl;
	cout<< d.back()<< endl;
	
	// to check the queue is empty
    d.pop_back();
    if(d.empty()){
    	cout <<" queue is empty"<<endl;
	}
	else{
		cout<< " queue is not empty"<< endl;
	}
	
	
	return 0;
}

//  output

12// push front
14// push back

// front  pop  krne  ke baad
14
14
// rear pop krne ke baad

 queue is empty