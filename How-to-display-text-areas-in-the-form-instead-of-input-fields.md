To enforce a text area you have to define **maxLength** in the xsd, which is above **250**

_example for **input field** (maxLength **below 250 or not given**!):_
```XML
  <xsd:simpleType name="stringEmptyShort">
    <xsd:restriction base="xsd:string">
      <xsd:minLength value="0" />
      <xsd:maxLength value="250" />
    </xsd:restriction>
  </xsd:simpleType>
  
  <xsd:simpleType name="stringNotEmptyShort">
    <xsd:restriction base="xsd:string">
      <xsd:minLength value="1" />
      <xsd:maxLength value="250" />
    </xsd:restriction>
  </xsd:simpleType>
```
_example for **text area** (maxLength above 250)_
```XML
<xsd:simpleType name="stringEmptyLong">
    <xsd:restriction base="xsd:string">
      <xsd:minLength value="0" />
      <xsd:maxLength value="10000" />
    </xsd:restriction>
  </xsd:simpleType>
  
  <xsd:simpleType name="stringNotEmptyLong">
		<xsd:restriction base="xsd:string">
			<xsd:minLength value="1" />
			<xsd:maxLength value="10000" />
		</xsd:restriction>
	</xsd:simpleType>
```