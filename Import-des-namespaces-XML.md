# XML Schema Definition (XSD)
pour vérifier la validité du fichier XML d'import 
Les structures XML pour importer se trouvent un peu plus bas sur cette page

```xml
<xs:schema attributeFormDefault="unqualified" elementFormDefault="qualified" xmlns:xs="http://www.w3.org/2001/XMLSchema">
    <xs:element name="namespace">
        <xs:complexType>
            <xs:sequence>
                <xs:element name="standardLabel" minOccurs="1" maxOccurs="unbounded">
                    <xs:complexType>
                        <xs:simpleContent>
                            <xs:extension base="xs:string">
                                <xs:attribute name="lang" use="required" type="xs:language" />
                            </xs:extension>
                        </xs:simpleContent>
                    </xs:complexType>
                </xs:element>
                <xs:element name="version" type="xs:string" minOccurs="0" maxOccurs="1" />
                <xs:element name="publishedAt" type="xs:dateTime" minOccurs="0" maxOccurs="1" />
                <xs:element name="contributors" type="xs:string" minOccurs="0" maxOccurs="1" />
                <xs:element name="referenceNamespace" type="xs:positiveInteger" minOccurs="0" maxOccurs="unbounded" />
                <xs:element name="description" minOccurs="0" maxOccurs="unbounded">
                    <xs:complexType>
                        <xs:simpleContent>
                            <xs:extension base="xs:string">
                                <xs:attribute name="lang" use="required" type="xs:language" />
                            </xs:extension>
                        </xs:simpleContent>
                    </xs:complexType>
                </xs:element>
                <xs:element name="classes" minOccurs="0" maxOccurs="unbounded">
                    <xs:complexType>
                        <xs:sequence>
                            <xs:element name="class" maxOccurs="unbounded">
                                <xs:complexType>
                                    <xs:sequence>
                                        <xs:element name="identifierInNamespace" minOccurs="0" maxOccurs="1">
                                            <xs:simpleType>
                                                <xs:restriction base="xs:string">
                                                    <xs:pattern value="\S+"/>
                                                </xs:restriction>
                                            </xs:simpleType>
                                        </xs:element>
                                        <xs:element name="identifierInURI" minOccurs="0" maxOccurs="1">
                                            <xs:simpleType>
                                                <xs:restriction base="xs:string">
                                                    <xs:pattern value="\S+"/>
                                                </xs:restriction>
                                            </xs:simpleType>
                                        </xs:element>
                                        <xs:element name="standardLabel" maxOccurs="unbounded">
                                            <xs:complexType>
                                                <xs:simpleContent>
                                                    <xs:extension base="xs:string">
                                                        <xs:attribute name="lang" use="required" type="xs:language" />
                                                    </xs:extension>
                                                </xs:simpleContent>
                                            </xs:complexType>
                                        </xs:element>
                                        <xs:element minOccurs="0" maxOccurs="unbounded" name="subClassOf">
                                            <xs:complexType>
                                                <xs:simpleContent>
                                                    <xs:extension base="xs:string">
                                                        <xs:attribute name="referenceNamespace" type="xs:positiveInteger" use="optional" />
                                                    </xs:extension>
                                                </xs:simpleContent>
                                            </xs:complexType>
                                        </xs:element>
                                        <xs:element minOccurs="0" maxOccurs="unbounded" name="parentClassOf">
                                            <xs:complexType>
                                                <xs:simpleContent>
                                                    <xs:extension base="xs:string">
                                                        <xs:attribute name="referenceNamespace" type="xs:positiveInteger" use="optional" />
                                                    </xs:extension>
                                                </xs:simpleContent>
                                            </xs:complexType>
                                        </xs:element>
                                        <xs:element minOccurs="0" maxOccurs="unbounded" name="equivalentClass">
                                            <xs:complexType>
                                                <xs:simpleContent>
                                                    <xs:extension base="xs:string">
                                                        <xs:attribute name="referenceNamespace" type="xs:positiveInteger" use="optional" />
                                                    </xs:extension>
                                                </xs:simpleContent>
                                            </xs:complexType>
                                        </xs:element>
                                        <xs:element minOccurs="0" maxOccurs="unbounded" name="disjointWith">
                                            <xs:complexType>
                                                <xs:simpleContent>
                                                    <xs:extension base="xs:string">
                                                        <xs:attribute name="referenceNamespace" type="xs:positiveInteger" use="optional" />
                                                    </xs:extension>
                                                </xs:simpleContent>
                                            </xs:complexType>
                                        </xs:element>
                                        <xs:element name="textProperties" minOccurs="0" maxOccurs="1">
                                            <xs:complexType>
                                                <xs:sequence>
                                                    <xs:element name="scopeNote" minOccurs="0" maxOccurs="unbounded">
                                                        <xs:complexType mixed="true">
                                                            <xs:attribute name="lang" use="required" type="xs:language"/>
                                                        </xs:complexType>
                                                    </xs:element>
                                                    <xs:element name="example" minOccurs="0" maxOccurs="unbounded">
                                                        <xs:complexType mixed="true">
                                                            <xs:attribute name="lang" use="required" type="xs:language"/>
                                                        </xs:complexType>
                                                    </xs:element>
                                                    <xs:element name="contextNote" minOccurs="0" maxOccurs="unbounded">
                                                        <xs:complexType mixed="true">
                                                            <xs:attribute name="lang" use="required" type="xs:language" />
                                                        </xs:complexType>
                                                    </xs:element>
                                                    <xs:element name="bibliographicalNote" minOccurs="0" maxOccurs="unbounded">
                                                        <xs:complexType mixed="true">
                                                            <xs:attribute name="lang" use="required" type="xs:language" />
                                                        </xs:complexType>
                                                    </xs:element>
                                                </xs:sequence>
                                            </xs:complexType>
                                        </xs:element>
                                    </xs:sequence>
                                </xs:complexType>
                            </xs:element>
                        </xs:sequence>
                    </xs:complexType>
                </xs:element>
                <xs:element name="properties" minOccurs="0" maxOccurs="unbounded">
                    <xs:complexType>
                        <xs:sequence>
                            <xs:element name="property" maxOccurs="unbounded">
                                <xs:complexType>
                                    <xs:sequence>
                                        <xs:element name="identifierInNamespace" type="xs:string" minOccurs="0" maxOccurs="1" />
                                        <xs:element name="identifierInURI" minOccurs="0" maxOccurs="1">
                                            <xs:simpleType>
                                                <xs:restriction base="xs:string">
                                                    <xs:pattern value="\S+"/>
                                                </xs:restriction>
                                            </xs:simpleType>
                                        </xs:element>
                                        <xs:element name="label" maxOccurs="unbounded">
                                            <xs:complexType>
                                                <xs:sequence>
                                                    <xs:element name="standardLabel" type="xs:string"/>
                                                    <xs:element name="inverseLabel" type="xs:string" minOccurs="0"/>
                                                </xs:sequence>
                                                <xs:attribute name="lang" use="required" type="xs:language" />
                                            </xs:complexType>
                                        </xs:element>
                                        <xs:element minOccurs="0" maxOccurs="unbounded" name="subPropertyOf">
                                            <xs:complexType>
                                                <xs:simpleContent>
                                                    <xs:extension base="xs:string">
                                                        <xs:attribute name="referenceNamespace" type="xs:positiveInteger" use="optional" />
                                                    </xs:extension>
                                                </xs:simpleContent>
                                            </xs:complexType>
                                        </xs:element>
                                        <xs:element minOccurs="0" maxOccurs="unbounded" name="parentPropertyOf">
                                            <xs:complexType>
                                                <xs:simpleContent>
                                                    <xs:extension base="xs:string">
                                                        <xs:attribute name="referenceNamespace" type="xs:positiveInteger" use="optional" />
                                                    </xs:extension>
                                                </xs:simpleContent>
                                            </xs:complexType>
                                        </xs:element>
                                        <xs:element minOccurs="0" maxOccurs="unbounded" name="equivalentProperty">
                                            <xs:complexType>
                                                <xs:simpleContent>
                                                    <xs:extension base="xs:string">
                                                        <xs:attribute name="referenceNamespace" type="xs:positiveInteger" use="optional" />
                                                    </xs:extension>
                                                </xs:simpleContent>
                                            </xs:complexType>
                                        </xs:element>
                                        <xs:element minOccurs="0" maxOccurs="unbounded" name="inverseOf">
                                            <xs:complexType>
                                                <xs:simpleContent>
                                                    <xs:extension base="xs:string">
                                                        <xs:attribute name="referenceNamespace" type="xs:positiveInteger" use="optional" />
                                                    </xs:extension>
                                                </xs:simpleContent>
                                            </xs:complexType>
                                        </xs:element>
                                        <xs:element maxOccurs="1" name="hasDomain">
                                            <xs:complexType>
                                                <xs:simpleContent>
                                                    <xs:extension base="xs:string">
                                                        <xs:attribute name="referenceNamespace" type="xs:positiveInteger" use="optional" />
                                                    </xs:extension>
                                                </xs:simpleContent>
                                            </xs:complexType>
                                        </xs:element>
                                        <xs:element maxOccurs="1" name="hasRange">
                                            <xs:complexType>
                                                <xs:simpleContent>
                                                    <xs:extension base="xs:string">
                                                        <xs:attribute name="referenceNamespace" type="xs:positiveInteger" use="optional" />
                                                    </xs:extension>
                                                </xs:simpleContent>
                                            </xs:complexType>
                                        </xs:element>
                                        <xs:element name="domainInstancesMinQuantifier" minOccurs="0" maxOccurs="1">
                                            <xs:simpleType>
                                                <xs:restriction base="xs:string">
                                                    <xs:pattern value="[0,1,2,3,4,5,n]"/>
                                                </xs:restriction>
                                            </xs:simpleType>
                                        </xs:element>
                                        <xs:element name="domainInstancesMaxQuantifier" minOccurs="0" maxOccurs="1">
                                            <xs:simpleType>
                                                <xs:restriction base="xs:string">
                                                    <xs:pattern value="[1,2,3,4,5,n]"/>
                                                </xs:restriction>
                                            </xs:simpleType>
                                        </xs:element>
                                        <xs:element name="rangeInstancesMinQuantifier" minOccurs="0" maxOccurs="1">
                                            <xs:simpleType>
                                                <xs:restriction base="xs:string">
                                                    <xs:pattern value="[0,1,2,3,4,5,n]"/>
                                                </xs:restriction>
                                            </xs:simpleType>
                                        </xs:element>
                                        <xs:element name="rangeInstancesMaxQuantifier" minOccurs="0" maxOccurs="1">
                                            <xs:simpleType>
                                                <xs:restriction base="xs:string">
                                                    <xs:pattern value="[1,2,3,4,5,n]"/>
                                                </xs:restriction>
                                            </xs:simpleType>
                                        </xs:element>
                                        <xs:element name="textProperties" minOccurs="0" maxOccurs="1">
                                            <xs:complexType>
                                                <xs:sequence>
                                                    <xs:element name="scopeNote" minOccurs="0" maxOccurs="unbounded">
                                                        <xs:complexType mixed="true">
                                                            <xs:attribute name="lang" use="required" type="xs:language" />
                                                        </xs:complexType>
                                                    </xs:element>
                                                    <xs:element name="example" minOccurs="0" maxOccurs="unbounded">
                                                        <xs:complexType mixed="true">
                                                            <xs:attribute name="lang" use="required" type="xs:language" />
                                                        </xs:complexType>
                                                    </xs:element>
                                                    <xs:element name="contextNote" minOccurs="0" maxOccurs="unbounded">
                                                        <xs:complexType mixed="true">
                                                            <xs:attribute name="lang" use="required" type="xs:language" />
                                                        </xs:complexType>
                                                    </xs:element>
                                                    <xs:element name="bibliographicalNote" minOccurs="0" maxOccurs="unbounded">
                                                        <xs:complexType mixed="true">
                                                            <xs:attribute name="lang" use="required" type="xs:language" />
                                                        </xs:complexType>
                                                    </xs:element>
                                                </xs:sequence>
                                            </xs:complexType>
                                        </xs:element>
                                    </xs:sequence>
                                </xs:complexType>
                            </xs:element>
                        </xs:sequence>
                    </xs:complexType>
                </xs:element>
            </xs:sequence>
        </xs:complexType>
    </xs:element>
</xs:schema>
```
# Import simple
Structure XML pour l'import d'un namespace sans namespaces références.
```xml
<namespace>
    <standardLabel lang=""></standardLabel>
    <version></version>
    <publishedAt></publishedAt>
    <contributors></contributors>
    <description lang=""></description>
    <classes>
        <class>
            <identifierInNamespace></identifierInNamespace>
            <identifierInURI></identifierInURI>
            <standardLabel lang=""></standardLabel>
            <subClassOf></subClassOf>
            <parentClassOf></parentClassOf>
            <equivalentClass></equivalentClass>
            <disjointWith></disjointWith>
            <textProperties>
                <scopeNote lang=""></scopeNote>
                <example lang=""></example>
            </textProperties>
        </class>
    </classes>
    <properties>
        <property>
            <identifierInNamespace></identifierInNamespace>
            <identifierInURI></identifierInURI>
            <label lang="">
                <standardLabel></standardLabel>
                <inverseLabel></inverseLabel>
            </label>
            <subPropertyOf></subPropertyOf>
            <parentPropertyOf></parentPropertyOf>
            <equivalentProperty></equivalentProperty>
            <inverseOf></inverseOf>
            <hasDomain></hasDomain>
            <hasRange></hasRange>
            <domainInstancesMinQuantifier></domainInstancesMinQuantifier>
            <domainInstancesMaxQuantifier></domainInstancesMaxQuantifier>
            <rangeInstancesMinQuantifier></rangeInstancesMinQuantifier>
            <rangeInstancesMaxQuantifier></rangeInstancesMaxQuantifier>
            <textProperties>
                <scopeNote lang=""></scopeNote>
                <example lang=""></example>
                <contextNote lang=""></contextNote>
                <bibliographicalNote lang=""></bibliographicalNote>
            </textProperties>
        </property>
    </properties>
</namespace>

<!--
<namespace> obligatoire et unique
    <standardLabel lang=""> obligatoire et unique par langue. Indiquer le label (Ex: CIDOC CRM v7.1.1)
    <version> Non obligatoire mais unique (Ex : 7.1.1)
    <publishedAt> Non obligatoire, indiquer un dateTime (exemple ici : http://books.xmlschemata.org/relaxng/ch19-77049.html)
    <contributors> Non obligatoire mais unique (Ex : Francesco Beretta, Vincent Alamercery)
    <description lang=""> Non obligatoire, peut être répété une fois par langue
    <classes> non obligatoire sinon unique
        <class> obligatoire si classes est définie, peut être repetée 
            <identifierInNamespace> obligatoire, indiquer l'identifier in namespace (Ex: E5)
            <identifierInURI> Non obligatoire, indiquer l'identifier utilisé pour les URI (Ex: E7_Activity)
            <standardLabel lang=""> obligatoire, peut être répétée. Le premier en anglais sera par défaut pour l'affichage sinon le premier défini. Indiquer le label (Ex: Event pour "en")
            <subClassOf> non obligatoire, peut être repetée, indiquer l'identifier (Ex: E2)
            <parentClassOf> non obligatoire, peut être repetée, indiquer l'identifier (Ex: E2)
            <equivalentClass> non obligatoire, peut être repetée, indiquer l'identifier (Ex: E2)
            <disjointWith> non obligatoire, peut être repetée, indiquer l'identifier (Ex: E2)
            <textProperties> obligatoire et unique
            <scopeNote lang=""> non obligatoire (mais recommandé) et unique par langue, indiquer le scope note (Ex: This classes comprises...)
            <example lang=""> non obligatoire, peut être repetée, indiquer un seul exemple (Ex: The birth of Cleopatra)
            <contextNote lang=""> non obligatoire, peut être repetée
            <bibliographicalNote lang=""> non obligatoire, peut être repetée

    <properties> non obligatoire sinon unique
        <property> obligatoire si properties est définie, peut être repetée 
            <identifierInNamespace> obligatoire, indiquer l'identifier in namespace (Ex: P5)
            <identifierInURI> Non obligatoire, indiquer l'identifier utilisé pour les URI (Ex: PE1_Service)
            <label> obligatoire et unique, définir langue. Le premier en anglais sera par défaut pour l'affichage sinon le premier défini.
            <identifierInURI> Non obligatoire, indiquer l'identifier utilisé pour les URI (Ex: E7_Activity)
            <standardLabel> obligatoire, unique, indiquer le standard label dans la langue définie sur la balise label. (Ex: consists of)
            <inverseLabel> non obligatoire, unique sinon (Ex: forms part of)
            <subPropertyOf> non obligatoire, peut être repetée (Ex: P2)
            <parentPropertyOf> non obligatoire, peut être repetée (Ex: P2)
            <equivalentProperty> non obligatoire, peut être repetée (Ex: P2)
            <inverseOf> non obligatoire, peut être repetée (Ex: P2)
            <textProperties> Non obligatoire et unique
            <scopeNote lang=""> non obligatoire (mais recommandé) et unique par langue (Ex: This property describes...)
            <example lang=""> non obligatoire, peut être repetée (Ex: The period "Révolution française" (E4)...)
            <contextNote lang=""> non obligatoire, peut être repetée
            <bibliographicalNote lang=""> non obligatoire, peut être repetée
-->
```
# Import avec des espaces de noms de référence
Structure XML pour l'import d'un namespace avec namespaces références. Ces espaces de noms de références doivent déjà être présents sur OntoME
```xml
<namespace>
    <!-- nom standard de la version du NS -->
    <standardLabel lang=""></standardLabel>
    <version></version>
    <publishedAt></publishedAt>
    <contributors></contributors>
    <referenceNamespace></referenceNamespace>
    <description lang=""> obligatoire et unique par langue (donc balise qui peut être répétée)
    <classes>
        <class>
            <identifierInNamespace></identifierInNamespace>
            <identifierInURI></identifierInURI>
            <standardLabel lang=""></standardLabel>
            <subClassOf></subClassOf>
            <subClassOf referenceNamespace=""></subClassOf>
            <parentClassOf></parentClassOf>
            <parentClassOf referenceNamespace=""></parentClassOf>
            <equivalentClass></equivalentClass>
            <equivalentClass referenceNamespace=""></equivalentClass>
            <disjointWith></disjointWith>
            <disjointWith referenceNamespace=""></disjointWith>
            <textProperties>
                <scopeNote lang=""></scopeNote>
                <example lang=""></example>
                <contextNote lang=""></contextNote>
                <bibliographicalNote lang=""></bibliographicalNote>
            </textProperties>
        </class>
    </classes>
    <properties>
        <property>
            <identifierInNamespace></identifierInNamespace>
            <identifierInURI></identifierInURI>
            <label lang="">
                <standardLabel></standardLabel>
                <inverseLabel></inverseLabel>
            </label>
            <subPropertyOf></subPropertyOf>
            <subPropertyOf referenceNamespace=""></subPropertyOf>
            <parentPropertyOf></parentPropertyOf>
            <parentPropertyOfreferenceNamespace=""></parentPropertyOf>
            <equivalentProperty></equivalentProperty>
            <equivalentProperty referenceNamespace=""></equivalentProperty>
            <inverseOf></inverseOf>
            <inverseOf referenceNamespace=""></inverseOf>
            <hasDomain></hasDomain>
            <hasDomain referenceNamespace=""></hasDomain>
            <hasRange></hasRange>
            <hasRange referenceNamespace=""></hasRange>
            <domainInstancesMinQuantifier></domainInstancesMinQuantifier>
            <domainInstancesMaxQuantifier></domainInstancesMaxQuantifier>
            <rangeInstancesMinQuantifier></rangeInstancesMinQuantifier>
            <rangeInstancesMaxQuantifier></rangeInstancesMaxQuantifier>
            <textProperties>
                <scopeNote lang=""></scopeNote>
                <example lang=""></example>
                <contextNote lang=""></contextNote>
                <bibliographicalNote lang=""></bibliographicalNote>
            </textProperties>
        </property>
    </properties>
</namespace>

<!--
<namespace> obligatoire et unique
    <standardLabel lang=""> obligatoire et unique par langue. Indiquer le label (Ex: CIDOC CRM v7.1.1)
    <version> Non obligatoire mais unique (Ex : 7.1.1)
    <publishedAt> Non obligatoire, indiquer un dateTime (exemple ici : http://books.xmlschemata.org/relaxng/ch19-77049.html)
    <contributors> Non obligatoire mais unique (Ex : Francesco Beretta, Vincent Alamercery)
    <referenceNamespace> Non obligatoire, peut être répété, indiquer l'ID OntoME du namespace référence
    <description lang=""> Non obligatoire, peut être répété une fois par langue
    <classes> non obligatoire sinon unique
        <class> obligatoire si classes est définie, peut être repetée 
            <identifierInNamespace> obligatoire, indiquer l'identifier in namespace (Ex: E5)
            <identifierInURI> Non obligatoire, indiquer l'identifier in namespace (Ex: E7_Activity)
            <standardLabel lang=""> obligatoire, peut être répétée. Le premier en anglais sera par défaut pour l'affichage sinon le premier défini. Indiquer le label (Ex: Event pour "en")
            <subClassOf> et <parentClassOf> non obligatoire, peut être repetée, indiquer l'identifier (Ex: E2). 
                (Lorsque referenceNamespace est indiqué, l'entité sera celle du NS indiqué, à défaut, l'entité sera celle du NS qu'on importe. Il doit être préalablement être déjà indiqué dans une balise referenceNamespace. Ce comportement est indique pour <equivalentClass>, <disjointWith>, <subPropertyOf>, <equivalentProperty>, <inverseOf>)
                referenceNamespace: indiquer l'ID OntoME
            <equivalentClass> non obligatoire, peut être repetée, indiquer l'identifier (Ex: E2)
            <disjointWith> non obligatoire, peut être repetée, indiquer l'identifier (Ex: E2)
            <textProperties> obligatoire et unique
                <scopeNote lang=""> non obligatoire (mais recommandé)  et unique par langue, indiquer le scope note (Ex: This classes comprises...)
                <example lang=""> non obligatoire, peut être repetée, indiquer un seul exemple (Ex: The birth of Cleopatra)

    <properties> non obligatoire sinon unique
        <property> obligatoire si properties est définie, peut être repetée 
            <identifierInNamespace> obligatoire, indiquer l'identifier in namespace (Ex: P5)
            <identifierInURI> Non obligatoire, indiquer l'identifier in namespace (Ex: PE1_Service)
            <label> obligatoire et unique, définir langue. Le premier en anglais sera par défaut pour l'affichage sinon le premier défini.
            <standardLabel> obligatoire, unique, indiquer le standard label dans la langue définie sur la balise label. (Ex: consists of)
            <inverseLabel> non obligatoire, unique sinon (Ex: forms part of)
            <subPropertyOf> et <parentPropertyOf> non obligatoire, peut être repetée (Ex: P2)
            <equivalentProperty> non obligatoire, peut être repetée (Ex: P2)
            <inverseOf> non obligatoire, peut être repetée (Ex: P2)
            <hasDomain> obligatoire (?) et unique, indiquer l'identifier (ex: C1) et éventuellement le referenceNamespace
            <hasRange> obligatoire (?) et unique, indiquer l'identifier (ex: C1) et éventuellement le referenceNamespace
            <domainInstancesMinQuantifier> indiquer 0 ou 1
            <domainInstancesMaxQuantifier> indiquer 1, 2, 3, 4, 5 ou n
            <rangeInstancesMinQuantifier>  indiquer 0 ou 1
            <rangeInstancesMaxQuantifier>  indiquer 1, 2, 3, 4, 5 ou n
            <textProperties> Non obligatoire et unique
                <scopeNote>  non obligatoire (mais recommandé)  et unique par langue (Ex: This property describes...)
                <example> non obligatoire, peut être repetée (Ex: The period "Révolution française" (E4)...)
-->
```