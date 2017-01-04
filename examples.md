#Examples
here are a few things that can help you get started with printHen


##what to do?
send a mail to "configured mailID" stating the number of copies you want to print and the range of pages you want to print(if any). Don't forget to attach the document. PrintHen supports almost all formats that are supported by openoffice. Hence PDF,doc, docx, xls, xlsx, odt and images are supported 

here are few examples for printing:


* **yo! print me two copies from page 4 to 5**

* **f@#k! print me two copies**

* **one copy**

* **dude need two printouts**

* **print me the 1st page**

* **print me page 6**

* **print from 5th page to 6th page five copies**

try different combinations and try to break the system so that we can make it more stable.

##Dont's
here are a few don'ts. These scenarios are not supported by the system.

* ~~page ranges like 3-4 or 5-6 are not supported as "hyphen" is parsed as negative number by wit.ai. (there is a way to work around this(regex ofcourse).still working on it)~~ This has been fixed. Now you can give ranges using hyphen

* printHen don't support multiple page ranges. So if u want to print from page 5 to 10 and then the same doc from page 15 to 20 you need to send two mails. This may not be a good solution but it is a design decision taken to reduce complexity. For more info check [design decisions](tech#design-decisions)

* when ordinal numbers are used, try to use the numeric based ordinal number like 3rd page, 4th page, 1st page instead of third page, fourth page and first page respectively. This is not a bug. Although our system parses this correctly, still there are scenarios which it is misinterpreted.

 
* please use only English. There is this friend of mine who always try Hindi and complaint that it is not working.
