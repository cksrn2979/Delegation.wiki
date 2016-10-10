<b>after 브랜치의 MyStack.java</b>



    package code2_10;
 
    import java.util.ArrayList;

    public class MyStack{
	    ArrayList <String> array=new ArrayList<String>();
	
   	    public void push(String element){
		    array.add(element);
 	    }
	
	    public String pop(){
		    return array.remove(array.size()-1);
	    }

    }

Delagation을 사용하여 수정한 코드이다.<br>
MyStack 클래스는 ArrayList를 상속 받지 않는다.<br>
클래스의 필드값으로 ArrayList를 선언하고,<br>
Stack에 필요한 메소드만을 사용하여 MyStack을 구현한다.<br>
이럴경우 불필요한 메소드의 상속을 막을 수 있다.<br>