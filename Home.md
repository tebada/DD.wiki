Welcome to the DD wiki!





    public static void main(String[] args) {
        System.out.println("Hello World!");
      Scanner input = new Scanner (System.in);
        System.out.println("Enter your username:");
        String username = input.nextLine();
        
        System.out.println("Enter your password:");
        String password = input.nextLine();
        
        int repeat = 0;
        int exit = 0;
        if ("Louie".equals(username)&&"1221".equals(password))
        {
         do{   
        System.out.println("Cafeteria");
        System.out.println("[A} = Drinks");
        System.out.println("[B] = Snacks");
        System.out.println("[C] = Exit");
        
        
        char Cafe = input.next().charAt(0);
        
            if (Cafe=='A'||Cafe=='a'){
              System.out.println("Drinks");
              System.out.println("[A} = Red Horse - 60");
              System.out.println("[B] = Coke Litro - 40");
              System.out.println("[C] = Alfonso - 280");  
              System.out.println("[D] = Emperador LN - 80");
              System.out.println("[E] = Exit");
              
              int Red_Horse = 50;
              int Coke_Litro = 60;
              int Alfonso = 80;
              int Emperador_LN = 70;
              
              System.out.println("choose your Drinks:");
              char drinks = input.next().charAt(0);
            
             if (drinks=='A' || drinks=='B' || drinks=='C' || drinks=='D'){
                  System.out.println("Enter the quantity:");
                  int quantity = input.nextInt();
                  
                  int total = 0;
                  
                  switch(drinks){
                        case 'A':
                          
                        total = Red_Horse * quantity;
                        System.out.println("total is: " + total);
                          break;
                          case 'B':
                          
                        total = Coke_Litro * quantity;
                        System.out.println("total is: " + total);
                          break;
                          case 'C':
                          
                        total = Alfonso * quantity;
                        System.out.println("total is: " + total);
                          break;
                          case 'D':
                          
                        total = Emperador_LN * quantity;
                        System.out.println("total is: " + total);
                          break;
                           default: 
                              System.out.println("Invalid!");
                  }
                  System.out.println("Enter your cash:");
                  int cash = input.nextInt();
                  
                  int balance = cash - total;
                  
                  System.out.println("your balance is: " + balance);
                  

            System.out.println("PRESS [1] TO ORDER AGAIN");
             repeat = input.nextInt();
            
            if (repeat==1){
                repeat = 1;
            }
            else{
                System.out.println("Invalid!");
            }
             }
             else if (drinks=='e'||drinks=='E'){
                 exit = 1;
            }
             else {
                 System.out.println("Invalid!");
             }
             
            }
  
            else if (Cafe=='B'||Cafe=='b'){
              System.out.println("Snacks");
              System.out.println("[A} = Sisig - 85");
              System.out.println("[B] = Tokwat Baboy - 70");
              System.out.println("[C] = Letchon Kawali - 60");  
              System.out.println("[D] = Kinilaw - 60");
              System.out.println("[E] = Exit");
              
              int Sisig = 85;
              int Tokwat_Baboy = 70;
              int Letchon_Kawali = 60;
              int Kinilaw = 60;
              
              System.out.println("choose your Snacks:");
              char Snacks = input.next().charAt(0);
            
             if (Snacks=='A' || Snacks=='B' || Snacks=='C' || Snacks=='D')
             {
                  System.out.println("Enter the quantity:");
                  int quantity = input.nextInt();
                  
                  int total = 0;
                  
                  switch(Snacks){
                        case 'A':
                          
                        total = Sisig * quantity;
                        System.out.println("total is: " + total);
                          break;
                          case 'B':
                          
                        total = Tokwat_Baboy * quantity;
                        System.out.println("total is: " + total);
                          break;
                          case 'C':
                          
                        total = Letchon_Kawali * quantity;
                        System.out.println("total is: " + total);
                          break;
                          case 'D':
                          
                        total = Kinilaw * quantity;
                        System.out.println("total is: " + total);
                          break;
                          default: 
                              System.out.println("Invalid!");
                  }
                  System.out.println("Enter your cash:");
                  int cash = input.nextInt();
                  
                  int balance = cash - total;
                  
                    System.out.println("your balance is: " + balance);
                    System.out.println("PRESS [1] TO ORDER AGAIN");
                    repeat = input.nextInt();
            
            if (repeat==1){
                repeat = 1;
            }
             }
             else if (Snacks=='e'||Snacks=='E'){
                 exit = 1;
            }
             else {
                 System.out.println("Invalid!");
             }
            }
            else if (Cafe=='c'||Cafe=='C'){
            break;
        }
        }while(1==repeat||exit==1);
            } 
            
        else {
            System.out.println("Wrong Password or Username");
        }
            
    }
}
    
