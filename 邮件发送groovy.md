import groovy.json.JsonSlurper;  
import javax.mail.BodyPart;  
import javax.mail.internet.MimeBodyPart;  
import javax.activation.FileDataSource;  
import javax.activation.DataHandler;  
import javax.mail.Multipart;  
import javax.mail.internet.MimeMultipart;  
import javax.mail.internet.MimeUtility;  
Multipart multipart = new MimeMultipart();  
def EmailContent = msg.getContent().getBodyPart(0).getContent()  
String newContent = """$EmailContent"""  
String filePath1 ="""${WORKSPACE}/postman_result/daas5.0_postman.html"""  
String filePath2 ="""${WORKSPACE}/appscan_task/daas105-vulnerability-scan-report.pdf"""  
String filePath3 ="""${WORKSPACE}/log/daas5.0_robot.html"""  
String filePath4 ="""${WORKSPACE}/result.txt""";  
file =new File(filePath4).getText();  
def subBuilds = build.getSubBuilds()  
subBuilds.each{  
    newContent += "<br>"  
    if (it.getResult() =~ /SUCCESS/){  
    newContent += """${it.getJobName()} - Build # ${it.getBuildNumber()} -  <span style="color:green;"> ${it.getResult()} </span>"""  
	}else{  
    newContent += """${it.getJobName()} - Build # ${it.getBuildNumber()} -  <span style="color:red;"> ${it.getResult()} </span>"""  
	}  
	if (it.getJobName() == /OceanMind_V5.0_PostInterface_DailyGet/){  
	newContent += "<br>"  
	newContent += """接口覆盖率：<span style="color:blue;"> ${file} </span>"""  
	}  
    newContent += "<br>构建日志：<br>"  
    newContent += "http://10.45.136.203:8080/jenkins/${it.getUrl()}"  
    newContent += "console"  
    newContent += "<br>历史变更记录：<br>"  
    newContent += "http://10.45.136.203:8080/jenkins/${it.getUrl()}"  
    newContent += "changes<br>"  
    newContent += "<br>"  
}  
BodyPart contentBodyPart = new MimeBodyPart();  
contentBodyPart.setContent(newContent, "text/html;charset=UTF-8");  
multipart.addBodyPart(contentBodyPart);  
if (filePath1 != null && !"".equals(filePath1)) {  
    BodyPart attachmentBodyPart = new MimeBodyPart();  
    FileDataSource dataSource = new FileDataSource(filePath1);  
    attachmentBodyPart.setDataHandler(new DataHandler(dataSource));  
    attachmentBodyPart.setFileName(MimeUtility.encodeWord(dataSource.getFile().getName()));  
    multipart.addBodyPart(attachmentBodyPart);  
}  
if (filePath2 != null && !"".equals(filePath2)) {  
    BodyPart attachmentBodyPart = new MimeBodyPart();  
    FileDataSource dataSource = new FileDataSource(filePath2);  
    attachmentBodyPart.setDataHandler(new DataHandler(dataSource));  
    attachmentBodyPart.setFileName(MimeUtility.encodeWord(dataSource.getFile().getName()));  
    multipart.addBodyPart(attachmentBodyPart );  
}  
if (filePath3 != null && !"".equals(filePath3)) {  
    BodyPart attachmentBodyPart = new MimeBodyPart();  
    FileDataSource dataSource = new FileDataSource(filePath3);  
    attachmentBodyPart.setDataHandler(new DataHandler(dataSource));  
    attachmentBodyPart.setFileName(MimeUtility.encodeWord(dataSource.getFile().getName()));  
    multipart.addBodyPart(attachmentBodyPart);  
}  
msg.setContent(multipart);  