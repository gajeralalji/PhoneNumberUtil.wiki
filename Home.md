* `Welcome to the PhoneNumberUtil wiki!`

* `This is what u may be looking for:`

* `Use this  java class to format or mask any number or String to desired format.`

`##  usage is very simple`


    public static void main(String[] args){
        String num = "ab12345*&67890";
       
        System.out.println(PhoneNumberUtil.formateToPhoneNumber(num,"(XXX)-XXX-XXXX",10));
    }

**Output :** (123)-456-7890