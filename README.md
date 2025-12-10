# -c-program-of-implementation-of-linked-list-into-stack.cpp

// c program of implementation of linked list into stack.cpp
#include <iostream>
using namespace std;

struct node{
    int info;
    node *next;
};

class stack{
    node *top;
	public:
	stack()
	{
		top=NULL;
	}
	void push(int item){
	    if(top==NULL){
	        top=new node;
	        top->info=item;
	        top->next=NULL;
	        return;
	    }
	    else {
	        node *t;
	        t=NULL;
	        t=new node;
	        t->info=item;
	        t->next=top;
	        top=t;
	    }
	}
	
	void pop(){
	    top=top->next;
	}
	
	void show()
	{
		node *t;
		t=top;
		while(t!=NULL)
		{
			cout<<t->info<<"\n";
			t=t->next;
		}
	}
	
};

int main() {
    stack st;
    st.push(5);
    st.push(10);
    st.push(15);
    st.pop();
    st.show();
    return 0;
}
