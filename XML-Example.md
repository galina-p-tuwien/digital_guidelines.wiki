# Partial Implementation of Section 6 of ISO 6946

## The Meta Language

This is a language that defines another, more specific, language. Each formal language can become the meta language for another. In this example, we use XML as a meta language to define the language of algorithms. Of course, this is not the only possible approach to defining the language of algorithms; it is the approach best suited to our specific purpose.

## The Language of Algorithms

The following XML schema excerpt demonstrates a way to define a generic algorith by specifying its constituent types:

```xml
<xs:complexType name="AlgorithmSignature">
	<xs:sequence>
		<xs:element name="Inputs" type="alg:Inputs"/>
		<xs:element name="Outputs" type="alg:Outputs"/>
	</xs:sequence>
	...
</xs:complexType>
```
The chaining of algorithms can be defined by the following type, which allows the inputs and outputs of various algorithms to be connected as needed:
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

## The Language of ISO 6946: an Instance of The Language of Algorithms

The language of algorithms we just defined can be used to define those parts of the ISO 6946 that behave like algorithms, e.g., equations:

```xml
<alg:Algorithm id="ISO.6946.Section.6.7.1.1.EQ3" name="Thermal resistance of homogeneous layers">
         <alg:Inputs>
             <alg:Input id="ISO.6946.Section.4.1.d" name="layer thickness" unit="m">
                 <alg:Type base_type="Double" multiplicity="Single"/>
             </alg:Input>
             <alg:Input id="ISO.6946.Section.4.1.λ" name="design thermal conductivity" unit="W/(mK)">
                 <alg:Type base_type="Double" multiplicity="Single"/>
             </alg:Input>
         </alg:Inputs>
         <alg:Outputs>
             <alg:Output id="ISO.6946.Section.4.1.R" name="thermal resistance" unit="m²K/W">
                 <alg:Type base_type="Double" multiplicity="Single"/>
             </alg:Output>
         </alg:Outputs>
</alg:Algorithm>
```

[ISO 6946: Thermal resistance of homogeneous layers](https://github.com/galina-p-tuwien/digital_guidelines/blob/main/examples/ISO6946_Test01.xml)

The same algorithm definition can be utilized for the specification of other generic calculations, e.g., for calculating the volume of a box:

```xml
<alg:Algorithm name="VolumeOfBox" id="length_based.VolumeOfBox">
	<alg:Inputs>
		<alg:Input name="baseArea" id="length_based.baseArea" unit="m²">
			<alg:Type base_type="Decimal" multiplicity="Single"/>
		</alg:Input>
		<alg:Input name="height" id="length_based.height" unit="m">
			<alg:Type base_type="Decimal" multiplicity="Single"/>
		</alg:Input>
	</alg:Inputs>
	<alg:Outputs>
		<alg:Output name="volume" id="length_based.volume" unit="m³">
			<alg:Type base_type="Decimal" multiplicity="Single"/>
		</alg:Output>
	</alg:Outputs>
</alg:Algorithm>
```

Here, we can demonstrate one of the significant advantages of using XML. Our definitions can be modular. For example, the same file that contains the code snippet above, also contains the following element:

```xml
<xi:include href="Algorithm_Test04.xml" xpointer="length_based.AreaOfRect">
	<xi:fallback></xi:fallback>
</xi:include>
```

It refers to the algorithm **AreaOfRect** defined in another file: ```Algorithm_Test04.xml```. This allows us to chain algorithms across file boundaries:

```xml
<alg:Connection source_algorithm="length_based.AreaOfRect"  source_output="length_based.area" 
                target_algorithm="length_based.VolumeOfBox" tagret_input="length_based.baseArea" />
```

## The Language of ISO 6946: an Instance of The Language of Grid Structures

Guidelines contain far more than just algorithms. In Section 6.7.2, ISO 6946 defines a grid that aids the calculation of the thermal transmittance of an inhomogeneous construction. Here is a snippet from that definition:

```xml
<xs:complexType name="Cell">
	<xs:sequence>
		<xs:element name="R_cell" type="gdl:ValueWSIUnit" minOccurs ="1" maxOccurs="1" nillable="false"/>
		<xs:element name="lambda" type="gdl:ValueWSIUnit" minOccurs ="1" maxOccurs="1" nillable="false"/>
	</xs:sequence>
	<xs:attribute name="Guid" type="xs:string" use="required"/>
	<xs:attribute name="id" type="xs:ID" use="required"/>
	<xs:attribute name="section_ref" type="xs:NCName" use="required"/>
	<xs:attribute name="layer_ref" type="xs:NCName" use="required"/>
</xs:complexType>
...
<xs:complexType name="GridAB12">
	<xs:sequence>
		<xs:element name="Cell" type="gdl:Cell" minOccurs ="4" maxOccurs="4" nillable="false"/>
		<xs:element name="Section" type="gdl:Section" minOccurs ="2" maxOccurs="2" nillable="false"/>
		<xs:element name="Layer" type="gdl:Layer" minOccurs ="2" maxOccurs="2" nillable="false"/>
		<xs:element name="Template_2Sections_2Layers" type="gdl:Cumulative" minOccurs ="1" maxOccurs="1" nillable="false"/>
	</xs:sequence>
</xs:complexType>
```

It defines a grid type consisting of 4 cells, 2 sections and 2 layers. The interdependencies among the cells, sections and layers are expressed as constraints in the realisation of the type: 

```xml
<xs:element name="Grid_2x2" type="gdl:GridAB12" nillable="true">
	<xs:key name="sectionKey">
		<xs:selector xpath="./gdl:Section"/>
		<xs:field xpath="@num"/>
	</xs:key>
	<xs:keyref name="sectionKeyRef" refer="gdl:sectionKey">
		<xs:selector xpath="./gdl:Cell"/>
		<xs:field xpath="@section_ref"/>
	</xs:keyref>

	<xs:key name="layerKey">
		<xs:selector xpath="./gdl:Layer"/>
		<xs:field xpath="@num"/>
	</xs:key>
	<xs:keyref name="layerKeyRef" refer="gdl:layerKey">
		<xs:selector xpath="./gdl:Cell"/>
		<xs:field xpath="@layer_ref"/>
	</xs:keyref>

	<xs:unique name="Section_Layer">
		<xs:selector xpath="./gdl:Cell"/>
		<xs:field xpath="@section_ref"/>
		<xs:field xpath="@layer_ref"/>
	</xs:unique>
</xs:element>
```

[The Full Grid Definition](https://github.com/galina-p-tuwien/digital_guidelines/blob/main/examples/XMLSchema_ISO6946.xsd)

A specific application of such a grid can look like this:

```xml
<Grid_2x2>
	<Cell Guid="cell_1A" id="cell_1A" section_ref="sA" layer_ref="L01">
		<R_cell unit="m_sq_K_per_W">
			<value>1.25</value>
		</R_cell>
		<lambda unit="W_per_m_and_K">
			<value>0.12</value>
		</lambda>
	</Cell>
	<!-- 3 more cells -->
	
	<Section Guid="sect_A" id="sect_A" num="sA">
		<R_sect unit="m_sq_K_per_W">
			<value>2.25</value>
		</R_sect>
		<f_sect unit="NONE">
			<value>0.4</value>
		</f_sect>
	</Section>
	<!-- section B-->

	<Layer Guid="lay_01" id="lay_01" num="L01">
		<R_layer unit="m_sq_K_per_W">
			<value>2.1</value>
		</R_layer>
		<d_layer unit="m">
			<value>0.15</value>
		</d_layer>
	</Layer>
	<!-- layer 2-->
</Grid_2x2>
```

The attributes **section_ref** and **layer_ref** in the cell element reference section A and layer 1 respectively, thereby setting the grid’s structure. Of course, we are not limited to such small grids. We can define model transformation rules for the expansion of a small grid model into one of an arbitrary size.

## Defining Compliance Checking Rules

Finally, based on the various formal languages we used to define elements of the ISO 6946, we can formulate compliance checking rules. The example below is the definition of a generic compliance checking rule:

```xml
<xs:complexType name="RuleDeclaration">
	<xs:attribute name="name" type="xs:string" use="optional"/>
	<xs:attribute name="xpath" type="xs:string" use="required"/>
	<xs:attribute name="expected" type="xs:string" use="required"/>
</xs:complexType>
```

And this is its concrete implementation as a unit check:

```xml
<rls:Rules …>
    <rls:Rule name="area" 
            xpath="//*[@semantic_tag='ISO.6946:2017.Section.4.1.A']/@unit" expected="m²"/>
	<rls:Rule name="thickness" 
            xpath="//*[@semantic_tag='ISO.6946:2017.Section.4.1.d']/@unit" expected="m"/>
	<rls:Rule name="surface coefficient of heat transfer"
            xpath="//*[@semantic_tag='ISO.6946:2017.Section.4.1.h']/@unit" expected="W/(m²K)"/>
	<rls:Rule name="ventilation rate"
            xpath="//*[@semantic_tag='ISO.6946:2017.Section.4.1.n']/@unit" expected="1/h"/>
	<rls:Rule name="thermal resistance"
            xpath="//*[@semantic_tag='ISO.6946:2017.Section.4.1.R']/@unit" expected="m²K/W"/>
	<rls:Rule name="thermal transmittance"
            xpath="//*[@semantic_tag='ISO.6946:2017.Section.4.1.U']/@unit" expected="W/(m²K)"/>
	<rls:Rule name="volume"
            xpath="//*[@semantic_tag='ISO.6946:2017.Section.4.1.V']/@unit" expected="m³"/>
    <rls:Rule name="design thermal conductivity"
            xpath="//*[@semantic_tag='ISO.6946:2017.Section.4.1.λ']/@unit" expected="W/(mK)" />
</rls:Rules>
```

## Modularity in Action

The example above demonstrates the flexibility of the digitalisation process of a guideline:

- It does not have to be complete;
- It can make use of multiple already existing definitions and combine them;
- It can be distributed over multiple files and multiple platforms.

[Some files to explore…](https://github.com/galina-p-tuwien/digital_guidelines/tree/main/examples)