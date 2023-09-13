//                           **************** BINARY SEARCH ****************


#include<iostream>
using namespace std;


int binarySearch(int arr[], int size, int key){
	int start = 0;
	int end = size-1;
	
	int mid = (start + end)/2;
	
	while(start <= end ){
		if(arr[mid] == key){
			return mid;
		}
		// go to right wala part
		if(key > arr[mid]){
			start = mid + 1; 
		}
		else{
			end = mid - 1;
		}
		mid = (start + end)/2;
	}
	return -1;
}

int main(){
	
	int even[6]= {2,4,6,8,12,18};
	int odd[5]= {3,8,11,14,16};
	
	int evenindex = binarySearch(even,6,19);
	cout<<"index of 19  is " << evenindex << endl;
	
	int oddindex = binarySearch(odd,5,80);
	cout<<"index of 80  is " << oddindex << endl;
	
	return 0;
	
	
}

// output in case of evenindex

index of 18 is 5
index of 12 is 4
/* jb element me value nhi diya ho tb us case me diya hua key
find krna ho to value -1 ayega */
index of 19  is -1

// output in case of oddindex

index of 8  is 1
/* jb element me value nhi diya ho tb us case me diya hua key
find krna ho to value -1 ayega */
index of 80  is -1