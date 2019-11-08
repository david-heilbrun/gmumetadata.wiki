# Metadata Application Profile 


# for Digital Collections


[TOC]


This document outlines standard usage of Dublin Core elements recommended for use in all digital collections of the Special Collections Research Center at George Mason University. Some collections may require more precise standards, but this document aims to integrate standards for digital collections metadata to a common denominator. 

At the moment these standards only apply to text and still image materials. Standards for moving images and sound recordings will be established at a later date.


<table>
  <tr>
   <td><strong>Element name</strong>
   </td>
   <td>Name of the element.
   </td>
  </tr>
  <tr>
   <td><strong>Required</strong>
   </td>
   <td>Is the element required for all items?
   </td>
  </tr>
  <tr>
   <td><strong>Dublin Core mapping</strong>
   </td>
   <td>Mapping to dcterms schema.
   </td>
  </tr>
  <tr>
   <td><strong>Label in MARS</strong>
   </td>
   <td>Label(s) for element in MARS DSpace repository.
   </td>
  </tr>
  <tr>
   <td><strong>Label in LUNA</strong>
   </td>
   <td>Label(s) for element in LUNA images repository.
   </td>
  </tr>
  <tr>
   <td><strong>Description</strong>
   </td>
   <td>Description of element.
   </td>
  </tr>
  <tr>
   <td><strong>Input standards</strong>
   </td>
   <td>Is a controlled vocabulary or encoding standard required?
   </td>
  </tr>
  <tr>
   <td><strong>Usage examples</strong>
   </td>
   <td>Examples of element usage.
   </td>
  </tr>
  <tr>
   <td><strong>Notes</strong>
   </td>
   <td>Any additional notes about usage in our digital platforms.
   </td>
  </tr>
</table>



# Core Elements {#core-elements}


## Identifier {#identifier}


<table>
  <tr>
   <td><strong>Element name</strong>
   </td>
   <td>Identifier
   </td>
  </tr>
  <tr>
   <td><strong>Required</strong>
   </td>
   <td>Yes
   </td>
  </tr>
  <tr>
   <td><strong>Dublin Core mapping</strong>
   </td>
   <td>dcterms:identifier
   </td>
  </tr>
  <tr>
   <td><strong>Label in MARS</strong>
   </td>
   <td>dc.identifier
<p>
Refined as dc.identifier.uri
   </td>
  </tr>
  <tr>
   <td><strong>Label in LUNA</strong>
   </td>
   <td>Item ID
   </td>
  </tr>
  <tr>
   <td><strong>Description</strong>
   </td>
   <td>A unique identifying string for the resource.
   </td>
  </tr>
  <tr>
   <td><strong>Input standards</strong>
   </td>
   <td>See below
   </td>
  </tr>
  <tr>
   <td><strong>Usage examples</strong>
   </td>
   <td>C0001B01F001_01.jpg
<p>
http://hdl.handle.net/1920/11625
   </td>
  </tr>
  <tr>
   <td><strong>Notes</strong>
   </td>
   <td>In MARS, unique URIs are assigned to each item upon ingest.
<p>
In LUNA, this is the filename created according to SCRC guidelines.
   </td>
  </tr>
</table>



## Title {#title}


<table>
  <tr>
   <td><strong>Element name</strong>
   </td>
   <td>Title
   </td>
  </tr>
  <tr>
   <td><strong>Required</strong>
   </td>
   <td>Yes
   </td>
  </tr>
  <tr>
   <td><strong>Dublin Core mapping</strong>
   </td>
   <td>dcterms:title
   </td>
  </tr>
  <tr>
   <td><strong>Label in MARS</strong>
   </td>
   <td>dc.title
   </td>
  </tr>
  <tr>
   <td><strong>Label in LUNA</strong>
   </td>
   <td>Title
   </td>
  </tr>
  <tr>
   <td><strong>Description</strong>
   </td>
   <td>A name given to the resource. Titles should be transcribed from the resource in hand if present. For resources that do not contain a title, one should be supplied that succinctly describes the content of the resource. Numerals may be added to distinguish resources in the same collection with the same title. 
   </td>
  </tr>
  <tr>
   <td><strong>Input standards</strong>
   </td>
   <td>None
   </td>
  </tr>
  <tr>
   <td><strong>Usage examples</strong>
   </td>
   <td>Senator Hattie W. Caraway (Ark) with 1938 Veterans of Foreign Wars (VFW)
<p>
War damage 1
<p>
Giles Biker to Harold Weeks. Part 1
   </td>
  </tr>
</table>



## Date {#date}


<table>
  <tr>
   <td><strong>Element name</strong>
   </td>
   <td>Date
   </td>
  </tr>
  <tr>
   <td><strong>Required</strong>
   </td>
   <td>Yes
   </td>
  </tr>
  <tr>
   <td><strong>Dublin Core mapping</strong>
   </td>
   <td>dcterms:date
   </td>
  </tr>
  <tr>
   <td><strong>Label in MARS</strong>
   </td>
   <td>dc.date.issued
   </td>
  </tr>
  <tr>
   <td><strong>Label in LUNA</strong>
   </td>
   <td>Date created
   </td>
  </tr>
  <tr>
   <td><strong>Description</strong>
   </td>
   <td>The principal date of production or publication of the resource. If a single date cannot be determined, use a range of dates or an uncertain date.
   </td>
  </tr>
  <tr>
   <td><strong>Input standards</strong>
   </td>
   <td>All dates, including uncertain dates and date ranges, should be expressed in Extended Date/Time Format (EDTF).
   </td>
  </tr>
  <tr>
   <td><strong>Usage examples</strong>
   </td>
   <td>1938-04-01
<p>
1936/1939
<p>
1937?
<p>
19XX
   </td>
  </tr>
</table>



## Type {#type}


<table>
  <tr>
   <td><strong>Element name</strong>
   </td>
   <td>Type
   </td>
  </tr>
  <tr>
   <td><strong>Required</strong>
   </td>
   <td>Yes
   </td>
  </tr>
  <tr>
   <td><strong>Dublin Core mapping</strong>
   </td>
   <td>dcterms:type
   </td>
  </tr>
  <tr>
   <td><strong>Label in MARS</strong>
   </td>
   <td>dc.type
   </td>
  </tr>
  <tr>
   <td><strong>Label in LUNA</strong>
   </td>
   <td>Type
   </td>
  </tr>
  <tr>
   <td><strong>Description</strong>
   </td>
   <td>A broad term expressing the nature of the digital resource.
   </td>
  </tr>
  <tr>
   <td><strong>Input standards</strong>
   </td>
   <td>Terms should be taken from the DCMI Type Vocabulary.
   </td>
  </tr>
  <tr>
   <td><strong>Usage examples</strong>
   </td>
   <td>Still Image
<p>
Moving Image
<p>
Text
   </td>
  </tr>
  <tr>
   <td><strong>Notes</strong>
   </td>
   <td>dc.type is used differently in the MARS submission form. Remapping will be a longer-term project.
   </td>
  </tr>
</table>



## Rights Statement {#rights-statement}


<table>
  <tr>
   <td><strong>Element name</strong>
   </td>
   <td>Rights Statement
   </td>
  </tr>
  <tr>
   <td><strong>Required</strong>
   </td>
   <td>Yes
   </td>
  </tr>
  <tr>
   <td><strong>Dublin Core mapping</strong>
   </td>
   <td>dcterms:rights
   </td>
  </tr>
  <tr>
   <td><strong>Label in MARS</strong>
   </td>
   <td>dc.rights
   </td>
  </tr>
  <tr>
   <td><strong>Label in LUNA</strong>
   </td>
   <td>Rights advisory
   </td>
  </tr>
  <tr>
   <td><strong>Description</strong>
   </td>
   <td>The copyright status of the resource. Prefer standardized statements that can be mapped to rightsstatements.org.
   </td>
  </tr>
  <tr>
   <td><strong>Input standards</strong>
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td><strong>Usage examples</strong>
   </td>
   <td>
   </td>
  </tr>
</table>



## Creator {#creator}


<table>
  <tr>
   <td><strong>Element name</strong>
   </td>
   <td>Creator
   </td>
  </tr>
  <tr>
   <td><strong>Required</strong>
   </td>
   <td>No
   </td>
  </tr>
  <tr>
   <td><strong>Dublin Core mapping</strong>
   </td>
   <td>dcterms:creator
   </td>
  </tr>
  <tr>
   <td><strong>Label in MARS</strong>
   </td>
   <td>dc.contributor.author
   </td>
  </tr>
  <tr>
   <td><strong>Label in LUNA</strong>
   </td>
   <td>Creator
   </td>
  </tr>
  <tr>
   <td><strong>Description</strong>
   </td>
   <td>An entity primarily responsible for making the resource. Can include persons, families, and corporate bodies.
   </td>
  </tr>
  <tr>
   <td><strong>Input standards</strong>
   </td>
   <td>Take names from an established authority file, such as the LCNAF, if possible. Uncontrolled personal names should be expressed in inverted order (surname, forename). For resources where a creator cannot be identified enter “Unknown.”
   </td>
  </tr>
  <tr>
   <td><strong>Usage examples</strong>
   </td>
   <td>Scott, Arthur E., 1917-1976
<p>
Federal Theatre Project (U.S.). National Service Bureau
<p>
Unknown
   </td>
  </tr>
</table>



## Description {#description}


<table>
  <tr>
   <td><strong>Element name</strong>
   </td>
   <td>Description
   </td>
  </tr>
  <tr>
   <td><strong>Required</strong>
   </td>
   <td>No
   </td>
  </tr>
  <tr>
   <td><strong>Dublin Core mapping</strong>
   </td>
   <td>dcterms:description
   </td>
  </tr>
  <tr>
   <td><strong>Label in MARS</strong>
   </td>
   <td>dc.description
   </td>
  </tr>
  <tr>
   <td><strong>Label in LUNA</strong>
   </td>
   <td>Summary
   </td>
  </tr>
  <tr>
   <td><strong>Description</strong>
   </td>
   <td>A summary or note that describes the resource and gives additional information not found in other fields.
   </td>
  </tr>
  <tr>
   <td><strong>Input standards</strong>
   </td>
   <td>None
   </td>
  </tr>
  <tr>
   <td><strong>Usage examples</strong>
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td><strong>Notes</strong>
   </td>
   <td>dc.description.abstract can be used as a more granular field for summaries in MARS.
   </td>
  </tr>
</table>



## Temporal Coverage {#temporal-coverage}


<table>
  <tr>
   <td><strong>Element name</strong>
   </td>
   <td>Temporal Coverage
   </td>
  </tr>
  <tr>
   <td><strong>Required</strong>
   </td>
   <td>No
   </td>
  </tr>
  <tr>
   <td><strong>Dublin Core mapping</strong>
   </td>
   <td>dcterms:temporal
   </td>
  </tr>
  <tr>
   <td><strong>Label in MARS</strong>
   </td>
   <td>dc.coverage.temporal
   </td>
  </tr>
  <tr>
   <td><strong>Label in LUNA</strong>
   </td>
   <td>Decade
<p>
Time Period
   </td>
  </tr>
  <tr>
   <td><strong>Description</strong>
   </td>
   <td>A term used to describe the time period of the main subject matter of the resource. For special collections materials, use to collocate items by decade of coverage.
   </td>
  </tr>
  <tr>
   <td><strong>Input standards</strong>
   </td>
   <td>Express decades as 1840s, 1920s, etc.
   </td>
  </tr>
  <tr>
   <td><strong>Usage examples</strong>
   </td>
   <td>1970s
   </td>
  </tr>
</table>



## Spatial Coverage {#spatial-coverage}


<table>
  <tr>
   <td><strong>Element name</strong>
   </td>
   <td>Spatial Coverage
   </td>
  </tr>
  <tr>
   <td><strong>Required</strong>
   </td>
   <td>No
   </td>
  </tr>
  <tr>
   <td><strong>Dublin Core mapping</strong>
   </td>
   <td>dcterms:spatial
   </td>
  </tr>
  <tr>
   <td><strong>Label in MARS</strong>
   </td>
   <td>dc.coverage.spatial
   </td>
  </tr>
  <tr>
   <td><strong>Label in LUNA</strong>
   </td>
   <td>Scope
   </td>
  </tr>
  <tr>
   <td><strong>Description</strong>
   </td>
   <td>A term used to describe the geographic component of the main subject matter of the resource. 
   </td>
  </tr>
  <tr>
   <td><strong>Input standards</strong>
   </td>
   <td>Use a controlled vocabulary such as LCSH or the Thesaurus of Geographic Names (TGN).
   </td>
  </tr>
  <tr>
   <td><strong>Usage examples</strong>
   </td>
   <td>Fairfax County (Va.)
<p>
Reston (Va.)
   </td>
  </tr>
</table>



## Subject (Uncontrolled) {#subject-uncontrolled}


<table>
  <tr>
   <td><strong>Element name</strong>
   </td>
   <td>Subject (Uncontrolled)
   </td>
  </tr>
  <tr>
   <td><strong>Required</strong>
   </td>
   <td>No
   </td>
  </tr>
  <tr>
   <td><strong>Dublin Core mapping</strong>
   </td>
   <td>dcterms:subject
   </td>
  </tr>
  <tr>
   <td><strong>Label in MARS</strong>
   </td>
   <td>dc.subject
   </td>
  </tr>
  <tr>
   <td><strong>Label in LUNA</strong>
   </td>
   <td>Keyword
   </td>
  </tr>
  <tr>
   <td><strong>Description</strong>
   </td>
   <td>All subject terms (which describe what the resource is about) that are not derived from a controlled vocabulary or thesaurus.
   </td>
  </tr>
  <tr>
   <td><strong>Input standards</strong>
   </td>
   <td>Format according to LCSH guidelines (capitalized, plural, omit initial articles, etc.).
   </td>
  </tr>
  <tr>
   <td><strong>Usage examples</strong>
   </td>
   <td>
   </td>
  </tr>
</table>



## Subject (Controlled) {#subject-controlled}


<table>
  <tr>
   <td><strong>Element name</strong>
   </td>
   <td>Subject (Controlled)
   </td>
  </tr>
  <tr>
   <td><strong>Required</strong>
   </td>
   <td>No
   </td>
  </tr>
  <tr>
   <td><strong>Dublin Core mapping</strong>
   </td>
   <td>dcterms:subject
   </td>
  </tr>
  <tr>
   <td><strong>Label in MARS</strong>
   </td>
   <td>dc.subject.lcsh
<p>
dc.subject.other 
   </td>
  </tr>
  <tr>
   <td><strong>Label in LUNA</strong>
   </td>
   <td>Subject
   </td>
  </tr>
  <tr>
   <td><strong>Description</strong>
   </td>
   <td>All subject terms (which describe what the resource is about) that are derived from a controlled vocabulary or thesaurus.
   </td>
  </tr>
  <tr>
   <td><strong>Input standards</strong>
   </td>
   <td>Use a controlled vocabulary such as LCSH or a locally controlled term. Do not subdivide by location or genre/form, those go in other fields. 
   </td>
  </tr>
  <tr>
   <td><strong>Usage examples</strong>
   </td>
   <td>Children
<p>
Armored trains
<p>
Advertising--Telephone companies
   </td>
  </tr>
  <tr>
   <td><strong>Notes</strong>
   </td>
   <td>In MARS, LCSH terms should go in a dc.subject.lcsh field, whereas any other controlled terms should go in a dc.subject.other field.
   </td>
  </tr>
</table>



## Genre/Form {#genre-form}


<table>
  <tr>
   <td><strong>Element name</strong>
   </td>
   <td>Genre/Form
   </td>
  </tr>
  <tr>
   <td><strong>Required</strong>
   </td>
   <td>No
   </td>
  </tr>
  <tr>
   <td><strong>Dublin Core mapping</strong>
   </td>
   <td>dcterms:medium
   </td>
  </tr>
  <tr>
   <td><strong>Label in MARS</strong>
   </td>
   <td>dc.format.medium
   </td>
  </tr>
  <tr>
   <td><strong>Label in LUNA</strong>
   </td>
   <td>Genre
   </td>
  </tr>
  <tr>
   <td><strong>Description</strong>
   </td>
   <td>A term used to describe what the resource is. Can be used to describe both the physical form and the intellectual genre.
   </td>
  </tr>
  <tr>
   <td><strong>Input standards</strong>
   </td>
   <td>Use a term from the Art & Architecture Thesaurus (AAT). For a brief list of commonly used terms, consult DPLA Metadata Application Profile Appendix C. If AAT does not have the desired term then a local term may be created.
   </td>
  </tr>
  <tr>
   <td><strong>Usage examples</strong>
   </td>
   <td>advertisements
<p>
photographs
   </td>
  </tr>
</table>



## Extent {#extent}


<table>
  <tr>
   <td><strong>Element name</strong>
   </td>
   <td>Extent
   </td>
  </tr>
  <tr>
   <td><strong>Required</strong>
   </td>
   <td>No
   </td>
  </tr>
  <tr>
   <td><strong>Dublin Core mapping</strong>
   </td>
   <td>dcterms:extent
   </td>
  </tr>
  <tr>
   <td><strong>Label in MARS</strong>
   </td>
   <td>dc.format.extent
   </td>
  </tr>
  <tr>
   <td><strong>Label in LUNA</strong>
   </td>
   <td>Original Extent
   </td>
  </tr>
  <tr>
   <td><strong>Description</strong>
   </td>
   <td>The size or dimensions of the physical resource. May also be used to express the number of pages/images for multi-page/image objects.
   </td>
  </tr>
  <tr>
   <td><strong>Input standards</strong>
   </td>
   <td>None
   </td>
  </tr>
  <tr>
   <td><strong>Usage examples</strong>
   </td>
   <td>5 x 8 in.
   </td>
  </tr>
</table>



## Is Part Of {#is-part-of}


<table>
  <tr>
   <td><strong>Element name</strong>
   </td>
   <td>Is Part Of
   </td>
  </tr>
  <tr>
   <td><strong>Required</strong>
   </td>
   <td>No
   </td>
  </tr>
  <tr>
   <td><strong>Dublin Core mapping</strong>
   </td>
   <td>dcterms:isPartOf
   </td>
  </tr>
  <tr>
   <td><strong>Label in MARS</strong>
   </td>
   <td>dc.relation.ispartof
   </td>
  </tr>
  <tr>
   <td><strong>Label in LUNA</strong>
   </td>
   <td>Collection
   </td>
  </tr>
  <tr>
   <td><strong>Description</strong>
   </td>
   <td>The name of the collection of which the resource is a part.
   </td>
  </tr>
  <tr>
   <td><strong>Input standards</strong>
   </td>
   <td>None
   </td>
  </tr>
  <tr>
   <td><strong>Usage examples</strong>
   </td>
   <td>Arthur E. Scott photograph collection
   </td>
  </tr>
</table>



## Source Location {#source-location}


<table>
  <tr>
   <td><strong>Element name</strong>
   </td>
   <td>Source Location
   </td>
  </tr>
  <tr>
   <td><strong>Required</strong>
   </td>
   <td>No
   </td>
  </tr>
  <tr>
   <td><strong>Dublin Core mapping</strong>
   </td>
   <td>dcterms:source
   </td>
  </tr>
  <tr>
   <td><strong>Label in MARS</strong>
   </td>
   <td>dc.source.location
   </td>
  </tr>
  <tr>
   <td><strong>Label in LUNA</strong>
   </td>
   <td>Physical Location
   </td>
  </tr>
  <tr>
   <td><strong>Description</strong>
   </td>
   <td>For digitized objects, information about how the original can be accessed.
   </td>
  </tr>
  <tr>
   <td><strong>Input standards</strong>
   </td>
   <td>None
   </td>
  </tr>
  <tr>
   <td><strong>Usage examples</strong>
   </td>
   <td>Box 34, Folder 2
   </td>
  </tr>
</table>



# Additional Elements {#additional-elements}


## Finding Aid {#finding-aid}


<table>
  <tr>
   <td><strong>Element name</strong>
   </td>
   <td>Finding Aid
   </td>
  </tr>
  <tr>
   <td><strong>Required</strong>
   </td>
   <td>No
   </td>
  </tr>
  <tr>
   <td><strong>Dublin Core mapping</strong>
   </td>
   <td>dcterms:source
   </td>
  </tr>
  <tr>
   <td><strong>Label in MARS</strong>
   </td>
   <td>dc.source.findingaid
   </td>
  </tr>
  <tr>
   <td><strong>Label in LUNA</strong>
   </td>
   <td>Finding Aid
   </td>
  </tr>
  <tr>
   <td><strong>Description</strong>
   </td>
   <td>A link to the finding aid for an archival collection to which the resource belongs.
   </td>
  </tr>
  <tr>
   <td><strong>Input standards</strong>
   </td>
   <td>None
   </td>
  </tr>
  <tr>
   <td><strong>Usage examples</strong>
   </td>
   <td><a href="http://sca.gmu.edu/finding_aids/scotta.html">http://sca.gmu.edu/finding_aids/scotta.html</a> 
   </td>
  </tr>
</table>



## Abstract {#abstract}


<table>
  <tr>
   <td><strong>Element name</strong>
   </td>
   <td>Abstract
   </td>
  </tr>
  <tr>
   <td><strong>Required</strong>
   </td>
   <td>No
   </td>
  </tr>
  <tr>
   <td><strong>Dublin Core mapping</strong>
   </td>
   <td>dcterms:abstract
   </td>
  </tr>
  <tr>
   <td><strong>Label in MARS</strong>
   </td>
   <td>dc.description.abstract
   </td>
  </tr>
  <tr>
   <td><strong>Label in LUNA</strong>
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td><strong>Description</strong>
   </td>
   <td>Used to provide a short summary of the resource. A more granular field than Description.
   </td>
  </tr>
  <tr>
   <td><strong>Input standards</strong>
   </td>
   <td>None
   </td>
  </tr>
  <tr>
   <td><strong>Usage examples</strong>
   </td>
   <td>
   </td>
  </tr>
</table>



## Language {#language}


<table>
  <tr>
   <td><strong>Element name</strong>
   </td>
   <td>Language
   </td>
  </tr>
  <tr>
   <td><strong>Required</strong>
   </td>
   <td>No
   </td>
  </tr>
  <tr>
   <td><strong>Dublin Core mapping</strong>
   </td>
   <td>dcterms:language
   </td>
  </tr>
  <tr>
   <td><strong>Label in MARS</strong>
   </td>
   <td>dc.language
   </td>
  </tr>
  <tr>
   <td><strong>Label in LUNA</strong>
   </td>
   <td>Language
   </td>
  </tr>
  <tr>
   <td><strong>Description</strong>
   </td>
   <td>The language of the resource. Only recommended for resources not in English. 
   </td>
  </tr>
  <tr>
   <td><strong>Input standards</strong>
   </td>
   <td>Use ISO 639-2 language codes.
   </td>
  </tr>
  <tr>
   <td><strong>Usage examples</strong>
   </td>
   <td>ger
<p>
fre
   </td>
  </tr>
</table>



## Alternative Title {#alternative-title}


<table>
  <tr>
   <td><strong>Element name</strong>
   </td>
   <td>Alternative Title
   </td>
  </tr>
  <tr>
   <td><strong>Required</strong>
   </td>
   <td>No
   </td>
  </tr>
  <tr>
   <td><strong>Dublin Core mapping</strong>
   </td>
   <td>dcterms:alternative
   </td>
  </tr>
  <tr>
   <td><strong>Label in MARS</strong>
   </td>
   <td>dc.title.alternative
   </td>
  </tr>
  <tr>
   <td><strong>Label in LUNA</strong>
   </td>
   <td>Alternative Title
   </td>
  </tr>
  <tr>
   <td><strong>Description</strong>
   </td>
   <td>A secondary title for the resource. Used for parallel titles, cover titles, running titles, etc.
   </td>
  </tr>
  <tr>
   <td><strong>Input standards</strong>
   </td>
   <td>None
   </td>
  </tr>
  <tr>
   <td><strong>Usage examples</strong>
   </td>
   <td>
   </td>
  </tr>
</table>



## Contributor {#contributor}


<table>
  <tr>
   <td><strong>Element name</strong>
   </td>
   <td>Contributor
   </td>
  </tr>
  <tr>
   <td><strong>Required</strong>
   </td>
   <td>No
   </td>
  </tr>
  <tr>
   <td><strong>Dublin Core mapping</strong>
   </td>
   <td>dcterms:contributor
   </td>
  </tr>
  <tr>
   <td><strong>Label in MARS</strong>
   </td>
   <td>dc.contributor
   </td>
  </tr>
  <tr>
   <td><strong>Label in LUNA</strong>
   </td>
   <td>Contributor
   </td>
  </tr>
  <tr>
   <td><strong>Description</strong>
   </td>
   <td>Used for individuals, families, and corporate bodies that make significant contributions to the resource. For the principal creator(s) of the resource, use Creator.
   </td>
  </tr>
  <tr>
   <td><strong>Input standards</strong>
   </td>
   <td>Take names from an established authority file, such as the LCNAF, if possible. Uncontrolled personal names should be expressed in inverted order (surname, forename).
   </td>
  </tr>
  <tr>
   <td><strong>Usage examples</strong>
   </td>
   <td>
   </td>
  </tr>
</table>



## Original Publisher {#original-publisher}


<table>
  <tr>
   <td><strong>Element name</strong>
   </td>
   <td>Original Publisher
   </td>
  </tr>
  <tr>
   <td><strong>Required</strong>
   </td>
   <td>No
   </td>
  </tr>
  <tr>
   <td><strong>Dublin Core mapping</strong>
   </td>
   <td>dcterms:publisher
   </td>
  </tr>
  <tr>
   <td><strong>Label in MARS</strong>
   </td>
   <td>dc.publisher.original
   </td>
  </tr>
  <tr>
   <td><strong>Label in LUNA</strong>
   </td>
   <td>Original Publisher
   </td>
  </tr>
  <tr>
   <td><strong>Description</strong>
   </td>
   <td>The entity that is responsible for making the resource available. Transcribe from the resource in hand. 
   </td>
  </tr>
  <tr>
   <td><strong>Input standards</strong>
   </td>
   <td>None
   </td>
  </tr>
  <tr>
   <td><strong>Usage examples</strong>
   </td>
   <td>
   </td>
  </tr>
</table>



## Digital Publisher {#digital-publisher}


<table>
  <tr>
   <td><strong>Element name</strong>
   </td>
   <td>Digital Publisher
   </td>
  </tr>
  <tr>
   <td><strong>Required</strong>
   </td>
   <td>No
   </td>
  </tr>
  <tr>
   <td><strong>Dublin Core mapping</strong>
   </td>
   <td>dcterms:publisher
   </td>
  </tr>
  <tr>
   <td><strong>Label in MARS</strong>
   </td>
   <td>dc.publisher.digital
   </td>
  </tr>
  <tr>
   <td><strong>Label in LUNA</strong>
   </td>
   <td>Digital Publisher
   </td>
  </tr>
  <tr>
   <td><strong>Description</strong>
   </td>
   <td>The name of the organization that made this digital resource available.
   </td>
  </tr>
  <tr>
   <td><strong>Input standards</strong>
   </td>
   <td>Use a name established in the LCNAF.
   </td>
  </tr>
  <tr>
   <td><strong>Usage examples</strong>
   </td>
   <td>George Mason University. Libraries. Special Collections Research Center
   </td>
  </tr>
</table>



## Format {#format}


<table>
  <tr>
   <td><strong>Element name</strong>
   </td>
   <td>Format
   </td>
  </tr>
  <tr>
   <td><strong>Required</strong>
   </td>
   <td>No
   </td>
  </tr>
  <tr>
   <td><strong>Dublin Core mapping</strong>
   </td>
   <td>dcterms:format
   </td>
  </tr>
  <tr>
   <td><strong>Label in MARS</strong>
   </td>
   <td>dc.format
   </td>
  </tr>
  <tr>
   <td><strong>Label in LUNA</strong>
   </td>
   <td>Original Format
   </td>
  </tr>
  <tr>
   <td><strong>Description</strong>
   </td>
   <td>Used to give additional information about the physical format of the resource than is found in the Extent and Genre/Form fields.
   </td>
  </tr>
  <tr>
   <td><strong>Input standards</strong>
   </td>
   <td>None
   </td>
  </tr>
  <tr>
   <td><strong>Usage examples</strong>
   </td>
   <td>
   </td>
  </tr>
</table>