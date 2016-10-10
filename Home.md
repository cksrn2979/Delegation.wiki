Welcome to the Delegation wiki!


<b>before 브랜치의 MyStack.java</b>

    package code2_10;

    import java.util.ArrayList;

    public class MyStack<String> extends ArrayList<String> {
	
	    public void push(String element){
	    	add(element);
	    }
	
	    public String pop(){
		return remove(size()-1);
	    }

    }