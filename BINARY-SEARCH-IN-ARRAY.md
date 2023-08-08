#include <bits/stdc++.h>
using namespace std;
	
	int binarySearch(int a[],int n,int key){
		int s= 0,e= n-1;
		while(s<=e){
			int mid =(s+e)/2;
			
			if(a[mid] == key){
				return mid;
				
			}else if(a[mid]>key){
				e = mid-1;
			}else {
				s= mid + 1;
			}
		}
		return -1;	
	}
		int main(){
			
			int n;
			cin>>n;
			int a[n];
			for (int i=0;i<n;i++){
				cin>>a[i];
			}
			cout<<"enter key"<<endl;
			int key;
			cin>>key;
			
			sort(a,a+n);
			
			int pos = binarySearch(a,n,key);
			if (pos == -1){
				cout<<"key not found"<<endl;
			}else{
				cout<<"key  found at index"<<pos<<endl;
			}
		}
	//output


5
1 2 3 4 5
enter key
4
key  found at index3
// because enter the value is left to right

// OUTPUT

5
5 4 3 2 1
enter key
5
key  found at index4
// because enter the value right to left


//OUTPUT

5
1 2 3 4 5
enter key
9
key not found
// key not found because enter key is not present  in enter value
