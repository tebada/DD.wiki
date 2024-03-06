        
       DefaultTableModel tblModel = (DefaultTableModel)jTable2.getModel();

if(jTable2.getSelectedRowCount()==1)
        {
            tblModel.removeRow(jTable2.getSelectedRow());
            JOptionPane.showMessageDialog(this, "Successfully Deleted");
        }
        
        else
        {
                if(jTable2.getRowCount()==0)
                {
                JOptionPane.showMessageDialog(this, "No Record in the table");
                }
                else
                {
                JOptionPane.showMessageDialog(this, "Select Row To be Deleted");
                }
                
        }
                
     
    }                                        

    private void jButton1ActionPerformed(java.awt.event.ActionEvent evt) {                                         
        // TODO add your handling code here:
        
        
         if(jTextField1.getText().equals("")||jTextField1.getText().equals("")||jTextField1.getText().equals(""))
       {
       JOptionPane.showMessageDialog(this, "Please Input All Data in the Field");
       }
       else
       {
       String data[] = {jTextField1.getText(),jTextField2.getText(),jTextField3.getText()};
      
       
      DefaultTableModel tblModel = (DefaultTableModel)jTable2.getModel();
       
       
       tblModel.addRow(data);
       
       }
        
        
       
        
    }                                        
