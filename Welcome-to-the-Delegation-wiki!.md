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


MyStack 클래스는 ArrayList를 상속 받고 있다.<br>
상속관계는 is kind of 관계가 성립 되어야한다.<br>
만약 이 관계가 성립되지 않을 때에는 불필요한 속성값들이 상속된다.<br>
<br>
Stack의 기본 개념은 처음 들어 간 것은 마지막으로 나와야 한다(FILO)<br>
하지만 ArrayList는 단순 배열이기 때문에 상속관계는 성립되지 않는다.<br>
Stack is kind of ArrayList는 성립되지 않는 것이다.
<br>
이렇듯 is kind of 관계가 성립되지 않은 상태에서 상속을 받았기 때문에<br>
MyStack 클래스는 불필요한 ArrayList 클래스의 필드,메소드를 상속받는다.<br>

이와 같은 이유로 상속이 아닌 위임(Delegation) 사용 한다.<br>
<br><br><br>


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
