                        // LECTURE 5
                        
                        
   #include<iostream>
using namespace std;

int main(){

   int n;
   cin>>n;

   int a[n];
   for(int i=0;i<n;i++){
    cin>>a[i];
   }

   /// normal print left->right
cout<<"normal"<<endl;
   for(int i=0;i<n;i++){
    cout<<a[i]<<" ";
   }
   cout<<endl;

   /// reverse order right->left
  cout<<"reverse"<<endl;
   for(int i=n-1;i>=0;i--){
    cout<<a[i]<<" ";
   }

   return 0;
}
   
// OUTPUT
5
1 2 3 4 5
normal
1 2 3 4 5
reverse
5 4 3 2 1