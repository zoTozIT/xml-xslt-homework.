<?xml version="1.0" encoding="UTF-8"?>
<xsl:stylesheet version="1.0"
    xmlns:xsl="http://www.w3.org/1999/XSL/Transform">
    <xsl:key name="kByTeacher" match="course" use="teachers/teacher"/>
    <xsl:key name="kByKeyword" match="course" use="keywords/keyword"/>
    <xsl:template match="/courses">
        <html>
            <body>
                <h1>Наши курсы</h1>
                <h3>Курсы, которые читает Борисов И.О.</h3>
                <ul>
                    <xsl:apply-templates 
                        select="key('kByTeacher', 'Борисов И.О.')" 
                        mode="courseTitle"/>
                </ul>
                <h3>Курсы, которые используют XML</h3>
                <ul>
                    <xsl:apply-templates
                        select="key('kByKeyword', 'XML')"
                        mode="courseTitle"/>
                </ul>
                <h3>Курсы, которые читает Борисов И.О. и в которых есть XSLT</h3>
                <ul>
                    <xsl:apply-templates
                        select="key('kByTeacher', 'Борисов И.О.')[keywords/keyword='XSLT']"
                        mode="courseTitle"/>
                </ul>
            </body>
        </html>
    </xsl:template>
    <xsl:template match="course" mode="courseTitle">
        <li>
            <xsl:value-of select="title"/>
        </li>
    </xsl:template>

</xsl:stylesheet>
