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
* **Zuzana Dankovčíková** -- team lead, frontend
* **Patrik Cyprian** -- work with eXist db, backend, unit testing
* **Peter Köberling** -- creating XML file, XML schema
* **Jozef Živčic** -- XSLT transformation, data for unit testing

## Use case
After user will provide his name and password, he will be able to create new CV or edit an existing CV, depending on whether he was already registered. After providing all necessary data, he will be asked to choose language that should be used for generated CV. After clicking on download button, his CV in pdf format will be downloaded.

## Project outline
The frontend side will use Bootstrap css and JavaScript. The basic form validation will be done on the client side. After submitting the form, the data will be thansformed into XML by Java DOM API. It will be validated by XML Schema and user will be informed about if an error occures. If validation is successful, the XML file will be stored in eXist database. Then, XSLT transformation will be applied on it, producing LaTeX file. Lastly, the pdf file will be generated from the LaTeX source and sent to client for download.