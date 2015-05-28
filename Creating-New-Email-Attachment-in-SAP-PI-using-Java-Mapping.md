Recently I have gone through a requirement as explained below. 
Requirement:
Any Sender Adapter ===>`<Mapping> ` 
                                `<Source XML/>`   {Mapping Runtime}               
                                                   (Creating Multiple Flat File Using DOM)      
                                                   (Zipping few flat files)
                                                   (Creating Multiple Email Attachments)
                                                   (Email Packaging)
                               `<Email Package/>`
                      `</Mapping>`===> Receiver Mail Adapter

Output:
Sceen

Implementation:

(Creating Multiple Flat File Using DOM)
[FCC in ESR](http://scn.sap.com/docs/DOC-53784)

`public void transform(TransformationInput in, TransformationOutput out) throws StreamTransformationException {
try{
        	
        	//creating output attachment
            	OutputAttachments outAtt = out.getOutputAttachments();
           // Getting output stream to write email package
            	OutputStream os = out.getOutputPayload().getOutputStream();
      	
                 String CRLF = "\r\n";				// Read Here about CRLF http://stackoverflow.com/questions/9260126/what-are-the-differences-between-char-literals-n-and-r-in-java
           // Document Builder instantiation for parsing incoming document
                    DocumentBuilderFactory dbFactory = DocumentBuilderFactory.newInstance();
                    DocumentBuilder dBuilder = dbFactory.newDocumentBuilder();
                    Document doc = dBuilder.parse(in.getInputPayload().getInputStream());
                                                     
                    getTrace().addInfo("Start of parsing input xml");
                    
           //File1 Parser
			        File1 F1= new File1();
			        String f1=F1.parseF1(doc);
			        String file1Name="file1.txt"; 
                    
          //File2 Parser
                    File2 F2= new File2();
			        String f2=F2.parseF2(doc);
			        String file2Name="file2.txt";        		                           
	      //File3
                  
			        String f3="File 3 Content";
			        String file3Name="file3.txt";
          		        
         //Zipping 										
			        ByteArrayOutputStream baos = new ByteArrayOutputStream(); 
			        ZipOutputStream zos = new ZipOutputStream(baos);  
			        ZipEntry anEntry = null;   
			        zos.putNextEntry(new ZipEntry(file1Name));  
			        zos.write(f1.getBytes());  
			        zos.putNextEntry(new ZipEntry(file2Name));  
			        zos.write(f2.getBytes());
			        zos.closeEntry();           //Close each zipentry after writing it to stream  

			        zos.close();       //Close Zip Stream  
		  // Attaching Zip File
                Attachment newzipAttachment = out.getOutputAttachments().create("Notificcation" + ".zip", baos.toByteArray());   
                outAtt.setAttachment(newzipAttachment);  
 	                    	                   
                    
       			            
          // forming Email Package
                 String emailPackage= 
                 "<?xml version=\"1.0\" encoding=\"UTF-8\"?>"+CRLF+
                  "<ns:Mail xmlns:ns=\"http://sap.com/xi/XI/Mail/30\">"+CRLF+
                  "<Subject>Delivery notes</Subject>"+CRLF+
                   "<From>certificates@    .com</From>"+CRLF+
                    "<To>ambuj.mishra@      .com;someoneelse@   .com</To>"+CRLF+
			        "<Reply_To />"+CRLF+
                   	  "<Content_Type>text/plain</Content_Type>"+CRLF+
	                	"<Content_Disposition>attachment; filename="+"\""+file3Name+"\""+"</Content_Disposition>"+CRLF+
				           "<Content>"+f3+"</Content>"+CRLF+
                    	        "</ns:Mail>";
                  
                     
                       // outAtt.removeAttachment("Notification.zip");	               


				 // writing Email Package
                     os.write(emailPackage.getBytes());                 
                     
                     os.flush();
                     os.close();                                      				             
                                    
        	 }
             catch (Exception e)
             {
                 throw new StreamTransformationException(e.getMessage());
             }
																												 }
 
public class File1
{
	public String parseF1(Document doc) throws ParseException {
		return "file 1 content";				// DOM to flat file, refer this http://scn.sap.com/docs/DOC-53784
	}
}

public class File2
{
	public String parseF2(Document doc) throws ParseException {
		return "file 2 content";  // DOM to flat file, refer this http://scn.sap.com/docs/DOC-53784
	}
}												}`

imports:
java.util.zip.*
javax.xml.parsers.DocumentBuilderFactory
javax.xml.parsers.DocumentBuilder
java.io.*

Open Ends: