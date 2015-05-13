# Web application for generating CVs

## Official assignment
###Webová aplikace na generování životopisů - Tým A

Tento projekt má za cíl vytvořit webovou aplikaci v programovacím jazyce Java, která umožní vygenerovat životopis.
Aplikace umožní následující:
* Vytvořit si profil. Aplikace bude umožňovat registraci a následně autentizaci uživatele.
* V tomto profilu vyplnit zákadní údaje obecně používané v životopisech (prac. zkušenosti, vzdělání, kontaktní informace) a tyto budou uloženy v XML souborech či (alternativně XML databázi).
* Vygenerovat si životopis ve formátu PDF
* Aplikace bude obsahovat jednoduchý překlad těch částí CV, které jsou obecné (například hlavička "Vzdělání", "Education").
K vygenerování životopisu využijte Latex. Konkrétně použijte nějaký styl, který se vám líbí (můžete nalézt pomocí http://ctan.org/). Nejdříve zkonvertujte XML pomocí XSLT transformace a následně spusťte Latex k vygenerování PDF.

Jako servletový kontejter použijte buďto Jetty nebo Tomcat.

Projekt musí být jednotkově testován.

## Team
* **Zuzana Dankovčíková** -- team lead, whole UI logic including frontend and servlets
* **Patrik Cyprian** -- service for managing users' accounts and service for generating CVs working with all other components of the application (includes runnging of XML Schema, XSLTransformation to TeX and generating the PDF file)
* **Peter Köberling** -- services for conversion of JSON to XML and vice versa, providing well defined structure of XML file (including XML Schema) and corresponging structure of JSON file
* **Jozef Živčic** -- XSLT transformation, unit testing

## Use case
User can create a user account and then log in. After user will provide his name and password, he will be able to create new CV or edit an existing CV. After providing all necessary data, he will be asked to choose language that should be used for generated CV. After clicking on download button, his CV in pdf format will be downloaded.
Once CV per users account can be created.

## Project outline
The frontend side will use Bootstrap CSS and JavaScript framwork AngularJS. The basic form validation will be done on the client side. After submitting the form, the data will be thansformed from JSON to XML. It will be validated by XML Schema and user will be informed if an error occures. If validation is successful, the XML file will be stored into a file on disc. Then, XSLT transformation will be applied on it, producing LaTeX file. Lastly, the pdf file will be generated from the LaTeX source and sent to client for download.