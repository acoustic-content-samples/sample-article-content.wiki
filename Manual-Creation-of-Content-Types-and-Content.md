The following information is provided as a description of how you could manually create the content type and content associated with this sample package.  Note that you cannot create two content types with the same name, so if you have already pushed the sample-article-content package with wchtools, then you would need to change the names below in order to follow along with the manual steps.

## Taxonomy and Categories
Create a "Article" taxonomy with different categories: In the Watson Content Hub user interface, under Content Model -> Taxonomies, create a taxonomy named "Article" by clicking the "Create taxonomy" button. Add a few categories (eg: "Travel", "Lifestyle", "Fashion", "Tech", etc) by clicking the "Add parent category" button. 

## Image Profile
Create a "Article" Image profile with a "thumbnail" rendition: In the WCH user interface, under Content Model -> Image profiles, create an image profile named "Article" by clicking the "Create image profile" button. Create a rendition with:

    Label: thumbnail
    Key: thumbnail (this should fill in automatically)
    Width: 800
    Height: 500 Click the Add rendition button to complete the image profile. The thumbnail rendition will be used when rendering the site's card view.

## Content Type
Create a "Article" content type: In the WCH user interface, under Content Model -> Content types, create a content type named "Article" with the following elements.

    To set the "custom display" values, click on the little gear icon for the element.

|Element name | Element type | Element custom display settings |
| --- | --- | --- |
|Title | Text | (none) |
|Summary | Text | (none) |
|Author	| Text | (none) |
|Body | Text | Multi line, Field width: 100, Field height: 10 |
|Image | Image | Image profiles: Article |
|Publish Date | Date (Field type "Single date") | (none) |
|Category | Category | Select category: Article |

## Content Items
Create some sample content items using the Article content type: Go to Content -> My content and assets, and click the "Compose" link and select the "Article" content type. 

Fill in all the fields. Repeat to add various items to the different categories (to fill out the navigation).
