# Lower-to-Uppercase-in-a-String
package String;

public class lowertoUppercase {
    public static void main(String[] args) {
        String result=" ";
        String s="hello";
        for(int i=0;i<s.length();i++){
            char ch=s.charAt(i);
            if(ch>='a' && ch<='z'){
                ch=(char)(ch-32);


            }
            result=result+ch;
        }
        System.out.println(result);
    }
}
