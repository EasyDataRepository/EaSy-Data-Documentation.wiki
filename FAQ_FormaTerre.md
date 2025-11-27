# FAQ du pôle FormaTerre, données de terre solide

<img width="594" alt="EaSyData_PNG" src="https://github.com/EasyDataRepository/EaSy-Data-Documentation/assets/171562715/d326a11f-d395-4f8f-9bee-d618951a91d1">



EaSy Data - FormaTerre

# Frequently Asked Questions (FAQ)

### What is EaSy Data?

EaSy Data is the "Earth System Data Repository", the national-level reference repository for Earth System and Environment (https://cat.opidor.fr/index.php/EaSy_Data).


### Why should I upload my data on EaSy Data?

EaSy Data delivers DOIs (Digital Object Identifiers), which facilitates tracability of authorship of datasets.

Datasets uploaded on EaSy Data will be harvested by the national-level science repository https://recherche.data.gouv.fr/fr.

EaSy Data has been developed to host datasets produced by researchers, to help them comply with Open Science principles: on EaSy Data, the datasets are Findable, Accessible, Interoperable and Reproductible (FAIR).

Uploading your dataset on EaSy Data complies with the principles of Open Science, which is increasingly asked by scientific journals for publications.

For example, see the [American Geophysical Union recommendations](https://www.agu.org/publications/authors/journals/data-software-for-authors):

> *The data that supports the research reported in your manuscript must be deposited in a community accepted, trusted repository. When identifying the most appropriate repositories for your data, first, refer to the Data and Software Sharing Guidance for Authors Submitting to AGU Journals/Publications below. We recommend a repository that specializes in the data for your scientific domain as this will maximize the probability that the deposited data will be findable, accessible, interoperable and reusable (FAIR).*

### Why not use another repository?

Of course, you are free to upload your dataset on any other repository! However, keep in mind that these datasets will not necessarily be *discoverable* by other researchers. Getting a DOI is not a garantee for that. To facilitate discoverability, it is preferable to upload your dataset on a repository developed by a research community that understands the needs of researchers, and develops tools that facilitate searching and downloading datasets, which is the goal of EaSy Data. To achieve this goal, some work is required to comply with minimal principals, including adding *standardized metadata* to your dataset. For instance, when you connect on EaSy Data, you can make a *geographic search*, which requires that a geographic bounding box is attached to every dataset. It is the role of EaSy Data moderators to provide guidance to authors on how to fill these metadata, and hence participate to this collective effort.

### What are the cases where I should not upload my data on EaSy Data?

* Already existing specialized repository

If an already existing specialized repository exists for your data, it is preferrable to upload the data on this repository.

* Non-georeferenced data

EaSy Data requires that all datasets are georeferenced. If your dataset cannot be ascribed geographic coordinates, or at least a geographic bounding box, then EaSy Data is not adapted to your need.


### What is the relationship between EaSy Data and FormaTerre?

EaSy Data has been developed by Data Terra, the french national Research Infrastructure (RI) for Earth System and Environment. Data Terra is divided into 5 "data and service hubs":
* Odatis : Ocean
* AERIS : Atmosphere
* PNDB : Biodiversity
* Theia : Continental Surfaces
* FormaTerre : Solid Earth

Depending on your scientific domain, you may be more connected to one of these data hubs. When you upload data on EaSy data, it is preferable to designate which data hub you are more accointed to (where?): this way, the EaSy Data is more likely to assign a moderator that is more familiar with your data and common practices in your domain.

FormaTerre is responsible for moderating datasets in the field of Solid Earth, including seismology, satellite geodesy, magnetotellurics, geochemistry.

### Dataset VS Deposit : how should I organize my files?

Content uploaded on EaSy Data is organized in two levels:
* "Repository" : this can be interpreted as a "folder" or a "directory", which may contain one or several "Datasets". Its description can be minimal, and should remain "high-level". It can be updated at any time.
*  "Dataset" : this is a sub-folder, where your data files are be actually stored. Its desription should be rich, to facilitate discovery and re-usability. After attribution of a DOI, its content will be frozen.

Visual example:

```
Repository
│
└─── Dataset #1
│   │───Readme.txt
│	│───Data file #1
│	└───Data file #2
│	.
│	.
│	└───Data file #n
|
└─── Dataset #2
.
.
.
└─── Dataset #n-> DOI n

```


### What is the process to get a DOI?

On EaSy Data, a Digital Object Identifiers(DOI) is attached to the "Dataset" level, not to the "Repository". Ater a DOI has been attributed to a Dataset, its content is frozen, and cannot be changed.

After a Dataset has been created, you can add a new Dataset to an already existing repository. If you do that, then you may need to update the description of the "Repository": that is why the "Repository" should not be frozen.

Here is the process leading to DOI attribution:

* Create Repository
* Create a Dataset within this Repository
* Fill in data and metadata
* Contact moderators, either:
	* 1. (preferred) Send email to formaterre-moderation-easydata@data-terra.org
	* 2. (alternative) click on "Publish and request DOI"
* Moderators will inspect your submission (repository and dataset), and will iterate with you (usually by email) to ask for updates and add any missing information, if needed.
* Once everything is up and right, a DOI is attributed to the Dataset. **Please keep in mind that the content of a Dataset (data and metadata) cannot be changed after a DOI has been attributed**


### How should I fill my Dataset?

First, you need to create a *Repository* (please see next point).

The *Dataset* typically contains:
* *Metadata*, including a geographic bounding box, a list of contributors (see recommendations below), a list of associated resources (typically, in the form of URLs or DOIs), and keywords.
* A `README.txt` file, which describes the content of the dataset, file-by-file. Whenever needed, please provide concrete information that will faciliate re-usability of the files (e.g. units, meaning of columns / bands, etc). If possible / suitable, you can provide a minimum working example on how to properly decode the data.
* One or serveral data files (see recommendations on data formats below).


### How should I fill my Repository?

A *Repository* may contain one or several *Datasets*. A *Repository* should contain high-level information that will facilitate discovery of the datasets. Minimum information includes:

* a title and a list of contributors
* a geographic bounding box
* a general description of the Datasets, to be written in the "Abstract" (without going into a file-by-file description).

Additionally, you can provide a number of keywords, and specify the scientific sub-domain of your repository. This information is useful to facilitate discovery of the dataset. We recommend to use both high-level (general) keywords and more specific terms to enable fine-grained categorization of the dataset.


### What kind of data files are accepted?

The following types of datasets are suited for a storage on EaSY Data:

* data associated with a scientific publication (formerly known as "Supplementary Datasets"). See an example [here](https://www.easydata.earth/#/public/search/metadata/2665424f-c6aa-4d62-8c83-6e81accf2445).
* synthetic datasets generated to train a machine learning model (see example here). Please note that these synthetic data must be georeferenced. See an example [here](https://www.easydata.earth/#/public/search/metadata/f127607d-3687-40d4-b0ef-98fba6aeb781).
* auxiliary information or internal parameters serving as input paramaters of a standard model. See an example [here](http://easydata.earth/#/public/search/metadata/41cf41f5-5a0c-47d0-b88d-a774e06e9012).

### What format should I choose for my data files?

It is preferable to use *standard* formats, that can be read by popular softwares:

* `.tif` for raster data, preferentially single-band (multi-band is possible, but less user-friendly), optionally cloud-optimized Geotiff. See an example [here](https://www.easydata.earth/#/public/search/metadata/3f9c129f-b1c4-4780-9fd1-74f0cce568ec).
* `.csv` for tabular data. See an example [here](https://www.easydata.earth/#/public/search/metadata/235f8c42-142b-40ee-9948-518e83554a7d).
* `.xml` or `.json` is also acceptable for dictionary-type data, but is not human-friendly. You may prefer to use `.yml` instead.
* `.quakeml` for earthquake catalogues. See an example [here](https://www.easydata.earth/#/public/search/metadata/d7b1d804-aa97-4fd8-9a23-2ff702656bdc).
* `.segy` for geophysical data. See an example [here](https://www.easydata.earth/#/public/search/metadata/65160698-fa14-4745-afbf-1020dde80b1f).
* `.hdf5` or `.netcdf` is acceptable for more complex datasets. Please provide a detailed description of content of the files in the README.txt.

In all cases, and as much as possible / feasible, it is recommended to :
* refrain from grouping data files into a zipped file, which makes discovery of the data files more complicated. Zipping of multiple files should be done if too many files are present in the dataset (typically, > 20). If zipped files are necessary, please place a subset of files, without unzipping them, in the dataset, to facilitate rapid identification of file content. If possible, please also highlight any high-level file in the dataset, by placing it outside of the zipped archive.
* provide a minimum and concrete working example on how to decode the data using a standard software in the README.txt, such as [GDAL](https://gdal.org/en/stable/) for `.tif`, [Panoply](https://www.giss.nasa.gov/tools/panoply/) for `.netcdf` or a standard Python library to parse `.json` or `.csv`, etc.
* write rich metadata inside your data files, as most advanced formats allow for specifying precious information that greatly facilitate re-usability, such as projection code (EPSG) and geotransform for geospatial imagery, or column names for `.csv` files, or additional fields specifying the units of arrays / lists in `.json` files.


### What kind of information may not be accepted?

* source code : best practice consists in placing software / code onto a code forge (e.g. GitLab, GitHub). Snapshots of the code by [Software Heritage](https://www.softwareheritage.org/?lang=fr) may be referenced, to ensure consistency of the version of the code associated with your dataset. The software ID information provided by Software Heritage (SWHID) can be provided in the "Resources" attached to the Dataset, under the "Code source en acces ouvert" category. See example [here](https://archive.softwareheritage.org/swh:1:dir:53d6328db7d35b348666768dfd31bec3ebe99c21).

* executable code : for security reasons, executable code is not allowed.

### Is there a limit to the file size?
* The size of a file must not exceed 5GB


### How do I credit contributors of the dataset?




### Is there an API for interrogating EaSY Data?

Yes, EaSY Data also serves a catalogue API, according to the OGC "CSW" standard. 

API end point: https://www.easydata.earth/api/csw

API Swagger:
https://easydata-swagger.vercel.app/#/

Learn more about the CSW standard : https://georezo.net/wiki/main/standards/csw


### What future improvements can I expect from EaSY Data?

* Versioning
* Wrapper for the CSW API
* Automatic suggestions for metadata

### Objectives

* Discoverability : favor rich metadata
* Trackability : EaSY data provides a DOI for every dataset, which allows for producers / authors to be credited.  
* Reproductibility : add MWE

### TODO
* add example of text to send to journal for DOI
* how to include proprietary information into TIFF metadata + MWE with Gdal