# Frequently Asked Questions (FAQ) - pôle FormaTerre, données de terre solide

<img width="594" alt="EaSyData_PNG" src="https://github.com/EasyDataRepository/EaSy-Data-Documentation/assets/171562715/d326a11f-d395-4f8f-9bee-d618951a91d1">


## What is EaSy Data?

EaSy Data is the "Earth System Data Repository", the national-level reference repository for Earth System and Environment (https://cat.opidor.fr/index.php/EaSy_Data).


## Why should I upload my data on EaSy Data?

EaSy Data delivers DOIs (Digital Object Identifiers), which facilitates tracability of authorship of datasets.

Datasets uploaded on EaSy Data will be harvested by the national-level science repository https://recherche.data.gouv.fr/fr.

EaSy Data has been developed to host datasets produced by researchers, to help them comply with Open Science principles: on EaSy Data, the datasets are Findable, Accessible, Interoperable and Reproductible (FAIR).

Uploading your dataset on EaSy Data complies with the principles of Open Science, which is increasingly asked by scientific journals for publications.

For example, see the [American Geophysical Union recommendations](https://www.agu.org/publications/authors/journals/data-software-for-authors):

> *The data that supports the research reported in your manuscript must be deposited in a community accepted, trusted repository. When identifying the most appropriate repositories for your data, first, refer to the Data and Software Sharing Guidance for Authors Submitting to AGU Journals/Publications below. We recommend a repository that specializes in the data for your scientific domain as this will maximize the probability that the deposited data will be findable, accessible, interoperable and reusable (FAIR).*

## Why use EaSy Data, and not another repository?

Whenever you'd like to publish a dataset, you first need to select a [trusted repository](https://www.ouvrirlascience.fr/selectionner-un-entrepot-thematique-de-confiance-pour-le-depot-de-donnees-methodologie-et-analyse-de-loffre-existante/). To make the best choice, you may consider following the [recommendations of RechercheDataGouv](https://recherche.data.gouv.fr/fr/guide/ou-deposer-et-publier-ses-donnees):
1. If your data can be handled by a specialized repository that has been developed specifically for your data type / format, then it may be the best choice. Indeed, added-value tools adapted to your dataset may be offered by the repository, such as interactive visualization, or spatial/temporal/spectral subsetting tools. For example, seismological data can be submitted to https://seismology.resif.fr/, bathymetric data to https://www.seanoe.org/, etc. Please check this [list of trusted repositories.](https://recherche.data.gouv.fr/en/repositories), and enquire about the eligibility of your dataset directly with the repository teams.
2. If your dataset cannot be handled by any specialized repository, a thematic repository of the domain should be selected. Please check this [list of thematic repositories.](https://recherche.data.gouv.fr/fr/page/centres-de-competences-disciplinaires). If your dataset falls within the domain of "Earth System and Environment", then EaSy Data is your preferred solution. Check the metadata that need to be filled to verify that your dataset can effectively be uploaded on EaSy Data (in particular the necessity to provide geographic coordinates / bounding box for your dataset - see below).
3. If your dataset does not comply with the requirements of EaSy Data, then you may prefer to select an institutional repository. 
4. In last recourse, you may submit your dataset directly onto the general-purpose repository Recherche.Data.Gouv : https://recherche.data.gouv.fr/fr.

Of course, you are free to upload your dataset on any other repository! However, keep in mind that these datasets will not necessarily be *discoverable* by other researchers: getting a DOI is not a guarantee for that. To facilitate discoverability, it is preferable to upload your dataset on a repository developed by a research community that understands the needs of researchers, and develops tools that facilitate searching and downloading datasets, which is the goal of EaSy Data. To make your dataset discoverable, some work is required to comply with minimal principles, including adding *standardized metadata* to your dataset. For instance, when you connect on EaSy Data, you can make a *geographic search*, which requires that a geographic bounding box is attached to every dataset. It is the role of EaSy Data moderators to provide guidance to authors on how to fill these metadata (see below).

## What are the cases where I should not upload my data on EaSy Data?

* Already existing specialized repository

If an already existing specialized repository exists for your data, it is preferable to upload the data on this repository. For example, if your dataset consists of bathymetric data, you may consider submitting your dataset to the [SEANOE](https://www.seanoe.org/) repository instead. 

* Non-georeferenced data

EaSy Data requires that all datasets are georeferenced. If your dataset cannot be associated with geographic coordinates, or at least to a geographic bounding box, then EaSy Data is not adapted to your need.

## What is the relationship between EaSy Data and FormaTerre?

EaSy Data has been developed by Data Terra, the french national Research Infrastructure (RI) for Earth System and Environment. Data Terra is divided into 5 "data and service hubs":
* Odatis : Ocean
* AERIS : Atmosphere
* PNDB : Biodiversity
* Theia : Continental Surfaces
* FormaTerre : Solid Earth

Depending on your scientific domain, you may be more connected to one of these data hubs. When you upload data on EaSy data, it is preferable to designate which data hub you are more acquainted to, by filling the `Thématiques` multiple-choice widget. This way, EaSy Data administrators are more likely to assign a moderator that is more familiar with your data and with common practices in your domain.

FormaTerre is responsible for moderating datasets in the field of Solid Earth, including seismology, satellite data, magnetotellurics, geochemistry.

## Dataset VS Repository : how should I organize my files?

Content uploaded on EaSy Data is organized in two levels:
* "Repository" : this can be interpreted as a "folder" or a "directory", which may contain one or several "Datasets". Its description can be minimal, and should remain "high-level". It can be updated at any time.
*  "Dataset" : this is a sub-folder, where your data files are be actually stored. Its desription should be rich, to facilitate discovery and re-usability. After attribution of a DOI, its content will be frozen.

Visual example:

```
Repository
│
└─── Dataset #1 -> DOI 1
│   │───Readme.txt
│	│───Data file #1
│	└───Data file #2
│	.
│	.
│	└───Data file #n
|
└─── Dataset #2 -> DOI 2
.
.
.
└─── Dataset #n -> DOI n

```

## What is a Resource and where to declare it?

A Resource refers to a web site, a source code, a publication ..., which carries relevant information about a Dataset. **It has to be declared at the DataSet level**, not at the Repository level.

Updated visual example:

```
Repository
│
└─── Dataset #1 -> DOI 1
│   │───Readme.txt
│	│───Data file #1
│	└───Data file #2
│	.
│	.
│	└───Data file #n
│   -> Resource #1 of Dataset #1
│   -> Resource #2 of Dataset #1
|   .
|   .
|   -> Resource #r1 of Dataset #1
|
└─── Dataset #2 -> DOI 2
│   -> Resource #1 of Dataset #2
|   .
|   . 
|   -> Resource #r2 of Dataset #2
.
.
.
└─── Dataset #n -> DOI n
│   -> Resource #1 of Dataset #n
|   .
|   . 
|   -> Resource #rn of Dataset #1

```

## How can I publish a dataset associated with a paper, and get a DOI for this dataset?

First, an important point should be made: on EaSy Data, a Digital Object Identifiers(DOI) is attached to the "Dataset" level, not to the "Repository". After a DOI has been attributed to a Dataset, its content is frozen, and cannot be changed. It is thus recommended to ask for attribution of an EaSY Data DOI *after* your paper is published. This requirement is not mandatory, but it facilitates cross-referencing of your paper and your dataset (you will be able to add the DOI of your paper to the "*Resources*" associated to your dataset, hence increase the visibility of your paper).

This being said, if you absolutely need to demonstrate that your dataset is going to be made available on an open data repository, you may use the example statement during submission of the paper:

> *Pending acceptance of the paper, we have prepared a draft Data Set associated with this paper, to be published via the Open Access Repository "EaSy Data". After the paper is published, the DOI of the paper will be added to the Data Set to allow for cross-referencing. The Data Set will then be accessible from `https://doi.org/10.57932/XXXX` (where XXX will be the identifier of the dataset). Please note that this link will only become active after acceptance of the paper. In the meantime, we have copy-pasted the content of the draft Data Set, and associated metadata, as an additional dataset attached to the present submission, for reviewers evaluation.*

## What is the process to get a DOI?

1. Create Repository
2. Create a Dataset within this Repository
3. Fill in data and metadata
4. Contact moderators, either:
	* 1. (preferred) Send email to formaterre-moderation-easydata@data-terra.org
	* 2. (alternative) click on "Publish and request DOI"
5. Moderators will inspect your submission (repository and dataset), and will iterate with you (usually by email) to ask for updates and add any missing information, if needed.
6. Once everything is up and right, a DOI is attributed to the Dataset. **Please keep in mind that the content of a Dataset (data and metadata) cannot be changed after a DOI has been attributed**

## How should I fill my Dataset?

First, you need to create a *Repository* (please see next point).

The *Dataset* typically contains:
* *Metadata*, including a geographic bounding box, a list of contributors (see recommendations below), a list of associated resources (typically, in the form of URLs or DOIs), and keywords.
* A `README.txt` file, which describes the content of the dataset, file-by-file. Whenever needed, please provide concrete information that will faciliate re-usability of the files (e.g. units, meaning of columns / bands, etc). If possible / suitable, you can provide a minimum working example on how to properly decode the data.
* One or serveral data files (see recommendations on data formats below).

## How should I fill my Repository?

A *Repository* may contain one or several *Datasets*. A *Repository* should contain high-level information that will facilitate discovery of the datasets. Minimum information includes:

* a title and a list of contributors
* a geographic bounding box
* a general description of the Datasets, to be written in the "Abstract" (without going into a file-by-file description).

Additionally, you can provide a number of keywords, and specify the scientific sub-domain of your repository. This information is useful to facilitate discovery of the dataset. We recommend to use both high-level (general) keywords and more specific terms to enable fine-grained categorization of the dataset.

Remember that the DOI is attached to the *Dataset*, and not to the *Repository*. The description of a Repository can be changed at any time, especially if you add another Dataset afterwards. Thus, requirements on metadata richness are not as strict for the *Repository* than they are for a *Dataset*.

## What types of datasets are accepted?

The following types of datasets are suited for a storage on EaSY Data:

* data associated with a scientific publication (formerly known as "Supplementary Datasets"). See an example [here](https://www.easydata.earth/#/public/search/metadata/2665424f-c6aa-4d62-8c83-6e81accf2445).
* synthetic datasets generated to train a machine learning model (see example here). Please note that these synthetic data must be georeferenced. See an example [here](https://www.easydata.earth/#/public/search/metadata/f127607d-3687-40d4-b0ef-98fba6aeb781).
* auxiliary information or internal parameters serving as input paramaters of a standard model. See an example [here](http://easydata.earth/#/public/search/metadata/41cf41f5-5a0c-47d0-b88d-a774e06e9012).

## What formats are accepted for data files?

It is preferable to use *standard* formats, that can be read by popular softwares:

* `.tif` for raster data, preferentially single-band (multi-band is possible, but less user-friendly), preferentially georeferenced (so-called "Geotiff"), optionally cloud-optimized (so-called "COG"). See an example [here](https://www.easydata.earth/#/public/search/metadata/3f9c129f-b1c4-4780-9fd1-74f0cce568ec).
* `.csv` for tabular data. See an example [here](https://www.easydata.earth/#/public/search/metadata/235f8c42-142b-40ee-9948-518e83554a7d).
* `.xml` or `.json` is also acceptable for dictionary-type data, but is not human-friendly. You may prefer to use `.yml` instead of `.xml`, and `.csv` instead of `.json`.
* `.quakeml` for earthquake catalogues. See an example [here](https://www.easydata.earth/#/public/search/metadata/d7b1d804-aa97-4fd8-9a23-2ff702656bdc).
* `.segy` for geophysical data. See an example [here](https://www.easydata.earth/#/public/search/metadata/65160698-fa14-4745-afbf-1020dde80b1f).
* `.hdf5` or `.netcdf` is acceptable for more complex datasets. Please provide a comprehensive description of content of the files in the README.txt, as these formats can be rather complex.

In all cases, and as much as possible / feasible, it is recommended to :
* refrain from grouping data files into a zipped file, which makes discovery of the data files more complicated. Zipping of multiple files should be done only when too many files are present in the dataset (typically, > 20). If zipped files are really necessary, please place a subset of the most important files, without unzipping them, directly at the root of the dataset, to facilitate rapid identification of dataset content. If possible, please also highlight any high-level file in the dataset, by placing it outside of the zipped archive.
* provide a minimum and concrete working example on how to unambiguously decode the data using a standard software in the README.txt, such as [GDAL](https://gdal.org/en/stable/) for `.tif`, [Panoply](https://www.giss.nasa.gov/tools/panoply/) for `.netcdf` or a standard Python library to parse `.json` or `.csv`, etc.
* write rich metadata inside your data files, as most advanced formats allow for specifying precious information that greatly facilitate re-usability, such as projection code (EPSG) and geotransform for geospatial imagery, or column names for `.csv` files, or additional fields specifying physical units `.netcdf` or `.hdf5` files.


## What kind of information may not be accepted?

* source code : best practice consists in placing software / code onto a code forge (e.g. GitLab, GitHub). Snapshots of the code by [Software Heritage](https://www.softwareheritage.org/?lang=fr) may be referenced, to ensure consistency of the version of the code associated with your dataset. The software ID information provided by Software Heritage (SWHID) can be provided in the "Resources" attached to the Dataset, under the "Code source en acces ouvert" category. See example [here](https://archive.softwareheritage.org/swh:1:dir:53d6328db7d35b348666768dfd31bec3ebe99c21).

* executable code : for security reasons, executable code is not allowed.

## Is there a limit to the file size?
* The size of a file must not exceed 5GB


## How do I credit contributors of the dataset?

Many kinds of *roles* can be associated to contributors of your dataset: author, co-author, funder, distributor, resource provider... Don't hesitate to add as many contributors as possible, which will be a way to recognize their contribution.

Whenever possible, also add their ORCID identifier.

<img width="520" height="440" alt="image" src="https://github.com/user-attachments/assets/9a3d12b1-f639-4b23-88ec-6771e132ba5a" />



## Is there an API for interrogating EaSY Data?

Yes, EaSY Data also serves a catalogue API, according to the OGC "CSW" standard. 

API end point: https://www.easydata.earth/api/csw

API Swagger:
https://easydata-swagger.vercel.app/#/

Learn more about the CSW standard : https://georezo.net/wiki/main/standards/csw

## What future improvements can I expect from EaSY Data?

* Versioning
* Wrapper for the CSW API
* Automatic suggestions for metadata

## TODO
* how to include proprietary information into TIFF metadata + MWE with Gdal