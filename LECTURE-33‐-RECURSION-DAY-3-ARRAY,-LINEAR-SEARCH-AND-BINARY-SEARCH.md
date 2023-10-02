
//                                        ****************RECURSION (DAY 3)****************
//  Q1).sorted the array by using recursion.arr[2 4 6 8 9]?

// ********ARRAY  BY RECURSION********

#include<iostream>
using namespace std;

bool isSorted(int *arr,int size){
	// base case
	if(size == 0|| size == 1){
		return true;
	}
	if (arr[0]> arr[1])
	return false;
	else{
		bool remainingpart = isSorted(arr + 1,size - 1);
		return remainingpart;
	  }
	}

int main(){
//	int arr[5]={2,4,6,8,9}; //sorted arr
//	int arr[5]={2,4,9,8,9};// unsorted arr
	int arr[5]={2,4,9,9,9};// sorted arr
	int size = 5;
	
	bool ans = isSorted(arr,size);
	
	if(ans){
		cout<<"array is sorted"<<endl;
	}
	else{
			cout<< "array is not sorted"<< endl;
		}

return 0;
}
// output
array is sorted // when arr[2,4,6,8,9]
array is not sorted// when arr[2,4,9,8,9]
array is sorted// when arr[2,4,9,9,9] q ki chhota se bada hai

// Q2). to find total sum of given array.arr[2 4 9 9 9 ]?

#include<iostream>
using namespace std;

int getSum(int *arr, int size){
	// base case
	if(size == 0){
		return 0;
	}
	if(size == 1)
	{

 return arr[0];
}
int remainingpart = getSum(arr+1, size-1);
int sum= arr[0]+ remainingpart;
return sum;
}
int main(){
	//int arr[5]={2,4,9,9,9};
	int arr[5]={2,4,9,8,5};
	int size = 5;
	
	int sum = getSum(arr,size);
	cout<< "sum is"<< sum<< endl;
	return 0; 
}

// output 
// total sum of given arr[2 4 9 9 9 9] are
sum is33
// total sum of given arr[2 4 8 9 5] are
sum is28



// Q3). to find the key value in the given array in . arr[3,5,1,2,6]?


// **********linear seaech BY RECURSION**********

#include<iostream>
using namespace std;

bool linearSearch(int arr[], int size, int k){
	// base case
	if(size == 0)
	return false;
	
	if(arr[0]== k){
		return true;
	}
	else{
		bool remainingpart = linearSearch(arr+1,size-1,k);
		return remainingpart;
		
	}
}

int main(){
	
	//int arr[5]= {3,5,1,2,6};// key present in this array
	int arr[5]= {3,5,1,7,6};// key absent in this array
	int size = 5;
	int key = 2;
	bool ans = linearSearch(arr, size,key);
	if (ans){
		cout<<"present"<< endl;
	}
	else{
	
		cout<<"absent"<< endl;
	}
	return 0;
}

//output
 find key value in array .key=2
{3,5,1,2,6};// key present in this array
present
{3,5,1,7,6};// key absent in this array
absent

//      ************** BINARY SEARCH BY USING RECURSION **************

#include<iostream>
using namespace std;


bool binarySearch(int *arr, int s, int e, int k){
	
	// base case
	
	// element not found
 if(s>e)
    return false;
    
    int mid = s +(e-s)/2;
    
    // element found
    if(arr[mid]== k)
return true;
    
    if(arr[mid]< k){
    	return binarySearch(arr,mid+1,e, k);
	}
	else{
		return binarySearch(arr,s,mid-1,k);
	}
}
	
	int  main(){
		
	//	int arr[6] = { 2,4,6,10,14,16};
			int arr[6] = { 2,4,6,10,14,18};
		int size = 6;
		int key = 16;
		
		cout<<"present or not"<< binarySearch(arr,0,5,key)<<endl;
		
		return 0;
	}

// output
present or not 1// when arr[ 2 4 6 10 14 16]

present or not 0 // when arr[ 2 4 6 10 14 18] and key value is 16
