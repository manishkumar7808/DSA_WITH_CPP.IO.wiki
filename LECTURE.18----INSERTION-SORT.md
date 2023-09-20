
//                            **************INSERTION SORT**************

#include<iostream>
using namespace std;
int main(){
	int n;
	cout<<"enter the element"<< endl;
	cin>> n;
	
	int arr[n];
	for(int i=0;i<n;i++){
		cin>> arr[i];
	}
	
	
	for(int i=1;i<n;i++){
		int current = arr[i];
		int j=i-1;
		while(arr[j]>current &&j>=0){
			arr[j+1]=arr[j];
			j--;
		}
		arr[j+1]=current;
		
	}
	for(int i=0;i<n;i++){
		cout<<arr[i]<<" ";
		cout<<endl;
	}
}

//output
enter the element
5
// unsorted element
2 9 7 22 4
// sorted element
2
4
7
9
22