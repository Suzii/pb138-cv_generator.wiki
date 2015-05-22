# XSLT Transformation
XSLT Transformation consisits of two main files. It is XSLT template and file with string constants used for internationalisation.
Both files can be found on [_cv-generator/src/main/java/cz/muni/fi/pb138/cv/transformation_](https://github.com/Suzii/pb138-cv_generator/tree/master/cv-generator/src/main/java/cz/muni/fi/pb138/cv/transformation)
This file [xml-to-tex.xsl](https://github.com/Suzii/pb138-cv_generator/blob/master/cv-generator/src/main/java/cz/muni/fi/pb138/cv/transformation/xml-to-tex.xsl) is used for transformation from input XML file, which meets terms of [XML Schema](https://github.com/Suzii/pb138-cv_generator/blob/master/cv-generator/src/main/resources/TestData/pb138-database/Utils/cv.xsd) into output LaTeX file. Output method for this stylesheet is _text_. 

## Internationalisation
As mentioned above, template is using internationalisation. This time, two languages are available. English and slovak language. When XSLT processor process templates and produces output LaTeX file, all string constants (e.g. Curriculum vitae, Personal details ...) are being fetched from separate file [texts.xml](https://github.com/Suzii/pb138-cv_generator/blob/master/cv-generator/src/main/java/cz/muni/fi/pb138/cv/transformation/texts.xml). To obtain data from another file is used XPath expression with calling function document(´´). This solution is very comfortable for further language extensions, since there is not need to modify existing template, you only need to define new element language with it´s id. An example could look like


    <language id="de">
        
        <curriculum-vitae>Lebenslauf</curriculum-vitae>

        <personal-details>PERSÖNLICHE DETAILEN</personal-details>

        <education>AUSBILDUNG</education>

        ...

    </language>

## Calling of the template
To call the template you need to add a parameter specifying output language, otherwise default language is english. Deciding which language to select is based on XPath expression, when is searching for an element <language> with id equals to the id specified in parameter. E.g.
`//language[@id = $cv-language]`. After this we only need to specify the element, whose text content will be on output e.g. `/name` and the output text constant will be in required language. To sum up the whole element is 

`<xsl:value-of select="$texts//language[@id = $cv-language]/name" />`

## Output LaTeX file

Output LaTeX file is mostly based on online accessible [file](https://www.overleaf.com/latex/templates/your-new-cv/xqzhcmqkqrtw#.VV7360_tlBd). For purpose of our project the LaTeX template was modified to meet our needs by modifying existing commands and adding new one. Sample LaTeX output can be found [here](https://github.com/Suzii/pb138-cv_generator/blob/master/sample_data/output.tex) and this file after transformation [here](https://github.com/Suzii/pb138-cv_generator/blob/master/sample_data/output.pdf).