Element | XML Element Mapping
--- | --- 
'ID':'...' | `<gmd:fileIdentifier><gco:CharacterString>`
'Title':'...' | `<gmd:identificationInfo><gmd:MD_DataIdentification><gmd:citation><gmd:CI_Citation><gmd:title><gco:CharacterString>`
'Abstract':'...' | `<gmd:identificationInfo><gmd:MD_DataIdentification><gmd:abstract><gco:CharacterString>`
'TopicCategory': '...' | `<gmd:identificationInfo><gmd:MD_DataIdentification><gmd:topicCategory><gmd:MD_TopicCategoryCode>`
'Keywords': [{'Value':'...', 'Vocab':'...'}] | 'Value': `<gmd:identificationInfo><gmd:MD_DataIdentification><gmd:descriptiveKeywords><gmd:MD_Keywords><gmd:keyword><gco:CharacterString>`
 | Vocab': `<gmd:identificationInfo><gmd:MD_DataIdentification><gmd:descriptiveKeywords><gmd:MD_Keywords><gmd:thesaurusName><gmd:CI_Citation><gmd:title><gco:CharacterString>`
'TemporalExtent': {'Begin':'yyyy-mm-ddTHH:MM:SS', 'End':'yyyy-mm-ddTHH:MM:SS'} | 'Begin': `<gmd:identificationInfo><gmd:MD_DataIdentification><gmd:extent><gmd:EX_Extent><gmd:temporalElement><gmd:EX_TemporalExtent><gmd:extent><gml:TimePeriod><gml:beginPosition>`
 | 'End': `<gmd:identificationInfo><gmd:MD_DataIdentification><gmd:extent><gmd:EX_Extent><gmd:temporalElement><gmd:EX_TemporalExtent><gmd:extent><gml:TimePeriod><gml:endPosition>`
'DatasetReferenceDate':'yyyy-mm-ddTHH:MM:SS' | <gmd:dateStamp><gco:DateTime>
'Lineage':'...' | `<gmd:dataQualityInfo<gmd:DQ_DataQuality><gmd:lineage><gmd:LI_Lineage><gmd:statement><gco:CharacterString>`
'SpatialResolution':'...' | `<gmd:identificationInfo><gmd:MD_DataIdentification><gmd:spatialResolution><gmd:MD_Resolution><gmd:distance><gco:Distance>`
'ResourceLocator':'...' | S3 Location of data file **Not from XML Import**
'AdditionalInformationSource':'...' | **Currently Blank** link to metadata catalog / CSW?
'DataFormat' | `<gmd:distributionInfo><gmd:MD_Distribution><gmd:distributionFormat><gmd:MD_Format><gmd:name><gco:CharacterString>`
'ResponsibleOrganisation': { | __Start Of Responsible Organisation Tag__
'Name':'...' | `<gmd:identificationInfo><gmd:MD_DataIdentification><gmd:pointOfContact><gmd:CI_ResponsibleParty><gmd:organisationName><gco:CharacterString>`
'Role':'...' | `<gmd:identificationInfo><gmd:MD_DataIdentification><gmd:pointOfContact><gmd:CI_ResponsibleParty><gmd:role><gmd:CI_RoleCode>`
'Email':'...' | `<gmd:identificationInfo><gmd:MD_DataIdentification><gmd:pointOfContact><gmd:CI_ResponsibleParty><gmd:contactInfo><gmd:CI_Contact><gmd:address><gmd:CI_Address><gmd:electronicMailAddress><gco:CharacterString>`
'Telephone':'...' | `<gmd:identificationInfo><gmd:MD_DataIdentification><gmd:pointOfContact><gmd:CI_ResponsibleParty><gmd:contactInfo><gmd:CI_Contact><gmd:phone><gmd:CI_Telephone><gmd:voice><gco:CharacterString>`
'Website':'...' | `<gmd:identificationInfo><gmd:MD_DataIdentification><gmd:pointOfContact><gmd:CI_ResponsibleParty><gmd:contactInfo><gmd:CI_Contact><gmd:onlineResource><gmd:CI_OnlineResource><gmd:linkage><gmd:URL>`
Address': { | __Start of Address Tag__
'DeliveryPoint':'...' | `<gmd:identificationInfo><gmd:MD_DataIdentification><gmd:pointOfContact><gmd:CI_ResponsibleParty><gmd:contactInfo><gmd:CI_Contact><gmd:address><gmd:CI_Address><gmd:deliveryPoint><gco:CharacterString>`
'City':'...' | `<gmd:identificationInfo><gmd:MD_DataIdentification><gmd:pointOfContact><gmd:CI_ResponsibleParty><gmd:contactInfo><gmd:CI_Contact><gmd:address><gmd:CI_Address><gmd:city><gco:CharacterString>`
'PostalCode':'...' | `<gmd:identificationInfo><gmd:MD_DataIdentification><gmd:pointOfContact><gmd:CI_ResponsibleParty><gmd:contactInfo><gmd:CI_Contact><gmd:address><gmd:CI_Address><gmd:postalCode><gco:CharacterString>`
'Country':'...' | `<gmd:identificationInfo><gmd:MD_DataIdentification><gmd:pointOfContact><gmd:CI_ResponsibleParty><gmd:contactInfo><gmd:CI_Contact><gmd:address><gmd:CI_Address><gmd:country><gco:CharacterString>`            }
} | __End of Address Tag__
} | __End of Responsible Party Tag__
'LimitationsOnPublicAccess':'...' | `<gmd:identificationInfo><gmd:MD_DataIdentification><gmd:resourceConstraints><gmd:MD_LegalConstraints><gmd:otherConstraints><gco:CharacterString>`
'UseConstraints':'...' | `<gmd:identificationInfo><gmd:MD_DataIdentification><gmd:resourceConstraints><gmd:MD_Constraints><gmd:useConstraints><gco:CharacterString>`
'Copyright':'...' | Currently Blank
'SpatialReferenceSystem':'...' | `<gmd:referenceSystemInfo><gmd:MD_ReferenceSystem><gmd:referenceSystemIdentifier><gmd:RS_Identifier><gmd:code><gco:CharacterString>`
'Extent': { 'Value': 'urn:ogc:def:crs:EPSG::4326', 'Vocab': 'http://www.epsg-registry.org/' } | Currently Static as we are always using a WGS84 extent
'MetadataDate':' 'yyyy-mm-ddTHH:MM:SS' | __Generated Time of metadata creation__
'MetadataPointOfContact': { | __Start Of Responsible Organisation Tag__
'Name':'...' | `<gmd:contact><gmd:CI_ResponsibleParty><gmd:organisationName><gco:CharacterString>`
'Role':'...' | `<gmd:contact><gmd:CI_ResponsibleParty><gmd:role><gmd:CI_RoleCode>`
'Email':'...' | `<gmd:contact><gmd:CI_ResponsibleParty><gmd:contactInfo><gmd:CI_Contact><gmd:address><gmd:CI_Address><gmd:electronicMailAddress><gco:CharacterString>`
'Telephone':'...' | `<gmd:contact><gmd:CI_ResponsibleParty><gmd:contactInfo><gmd:CI_Contact><gmd:phone><gmd:CI_Telephone><gmd:voice><gco:CharacterString>`
'Website':'...' | `<gmd:contact><gmd:CI_ResponsibleParty><gmd:contactInfo><gmd:CI_Contact><gmd:onlineResource><gmd:CI_OnlineResource><gmd:linkage><gmd:URL>`
'Address': { | __Start Of Address Tag__
'DeliveryPoint':'...' | `<gmd:contact><gmd:CI_ResponsibleParty><gmd:contactInfo><gmd:CI_Contact><gmd:address><gmd:CI_Address><gmd:deliveryPoint><gco:CharacterString>`
'City':'...' | `<gmd:contact><gmd:CI_ResponsibleParty><gmd:contactInfo><gmd:CI_Contact><gmd:address><gmd:CI_Address><gmd:city><gco:CharacterString>`
'PostalCode':'...' | `<gmd:contact><gmd:CI_ResponsibleParty><gmd:contactInfo><gmd:CI_Contact><gmd:address><gmd:CI_Address><gmd:postalCode><gco:CharacterString>`
'Country':'...' | `<gmd:contact><gmd:CI_ResponsibleParty><gmd:contactInfo><gmd:CI_Contact><gmd:address><gmd:CI_Address><gmd:country><gco:CharacterString>`
} | __End Of Address Tag__
} | __End of Contact Tag__
'ResourceType':'...' | <gmd:hierarchyLevel><gmd:MD_ScopeCode>
'BoundingBox': { | __Start Of Bounding Box Tag__
'North':float | `<gmd:identificationInfo><gmd:MD_DataIdentification><gmd:extent><gmd:EX_Extent><gmd:geographicElement><gmd:EX_GeographicBoundingBox><gmd:northBoundLatitude><gco:Decimal>`
'South':float | `<gmd:identificationInfo><gmd:MD_DataIdentification><gmd:extent><gmd:EX_Extent><gmd:geographicElement><gmd:EX_GeographicBoundingBox><gmd:southBoundLatitude><gco:Decimal>`
'East':float | `<gmd:identificationInfo><gmd:MD_DataIdentification><gmd:extent><gmd:EX_Extent><gmd:geographicElement><gmd:EX_GeographicBoundingBox><eastBoundLongitude><gco:Decimal>`
'West':float | `<gmd:identificationInfo><gmd:MD_DataIdentification><gmd:extent><gmd:EX_Extent><gmd:geographicElement><gmd:EX_GeographicBoundingBox><westBoundLongitude><gco:Decimal>`
} | __End Of Bounding Box Tag__
'RawMetadata': '...' | Raw XML String with whitespace removed