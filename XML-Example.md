# Partial Implementation of Section 6 of ISO 6946

The following XML schema file demonstrates an approach to defining a generic algorith by specifying its constituent types:

```xml
<xs:complexType name="AlgorithmSignature">
	<xs:sequence>
		<xs:element name="Inputs" type="alg:Inputs"/>
		<xs:element name="Outputs" type="alg:Outputs"/>
	</xs:sequence>
	...
</xs:complexType>
```
The chaining of algorithms can be defined by the following type:
```xml
<xs:complexType name="AlgorithmConnection">
	<xs:attribute name="source_algorithm" type="xs:IDREF" use="required"/>
	<xs:attribute name="source_output" type="xs:IDREF" use="required"/>
	<xs:attribute name="target_algorithm" type="xs:IDREF" use="required"/>
	<xs:attribute name="tagret_input" type="xs:IDREF" use ="required"/>
	<xs:attribute name="conversion_factor" type="xs:decimal" default="1"/>
</xs:complexType>
```

[The complete algorithm definition](https://github.com/galina-p-tuwien/digital_guidelines/blob/main/examples/XML_Schema_Algo2.xsd)

This is how this definition can be applied to the ISO 6946:

[Thermal resistance of homogeneous layers](https://github.com/galina-p-tuwien/digital_guidelines/blob/main/examples/ISO6946_Test01.xml)