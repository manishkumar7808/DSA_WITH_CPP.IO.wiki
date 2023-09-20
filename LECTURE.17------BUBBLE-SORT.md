
//                             ************BUBBLE SORT************

#include<iostream>
using namespace std;

int main(){
	
	int n;
	
	cout<<"enter the element"<<endl;
	cin>> n;
	
	int arr[n];
	for(int i=0;i<n;i++){
		cin>>arr[i];
	}
	
	int counter=1;
	while(counter< n){
		for(int i=0;i<n-counter;i++){
			if(arr[i]>arr[i+1]){
				int temp= arr[i];
				arr[i]=arr[i+1];
					arr[i+1]=temp;
				}
			}
			counter ++;
		}
		for(int i=0;i<n;i++){
			cout<<arr[i]<<" ";
			cout<<endl;
		}
	return 0;
}

// output
enter the element
5
// unsorted array
6 9 7  4 2
// sorted array
2
4
6
7
9

