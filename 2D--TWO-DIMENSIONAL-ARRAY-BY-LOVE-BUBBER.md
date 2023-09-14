//                            ****************** 2D ARRAY ******************

#include <iostream>  
using namespace std;
int main(){
	
	// create 2d array
	
	int arr[3][4];
	cout<< "enter the number"<<endl;
	
	// taking input -- row wise input
	for(int i=0;i<3;i++){
		for(int j=0;j<4;j++){
			cin>> arr[i][j];
		}
	}
	
		// taking input -- column wise input
	for(int i=0;i<4;i++){
		for(int j=0;j<3;j++){
			cin>> arr[j][i];
		}
	}
	// print
		for(int i=0;i<3;i++){
		for(int j=0;j<4;j++){
				cout<< arr[i][j] << " ";
			}
			cout<<endl;
	
}

return 0;
}
 
// output row wise
enter the number
1 2 3 4 5 6 7 8 9 10 11 12

1 2 3 4
5 6 7 8
9 10 11 12 

// output column wise
enter the number
1 2 3 4 5 6 7 8 9 10 11 12

1 4 7 10
2 5 8 11
3 6 9 12
