// **********************************POINTER **********************************

#include<iostream>
using namespace std;

int main()
{
	int a=10; // before change the value
	int* aptr=&a;
	
	cout<<*aptr<<endl;
	*aptr = 20;   // after change the value
	cout<<a<<endl;
	
	
	return 0;
}

// output
10
20