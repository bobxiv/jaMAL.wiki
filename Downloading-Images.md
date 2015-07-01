# Downloading Images
The animes and mangas usually have an image associated. Because downloading images will be a lot more demanding than the queries or the anime/manga lists jaMAL have a separated cache for them. The ImageDataBase class is used to manage the downloading of images and managing the cache. Then for example, you can get an anime information but only download the image if you need and after you get the basic information.

The cache will be saved in the default application's folder for the given platform inside a folder named "imageCache". Inside each image will be stored in the original format.

***
## Get an Image
To download an image you can use the GetImage method. It receives an anime or manga with an image URL and returns the image as an array of bytes in the original format (jpg) with the media id as name.

```C#
Anime fma = MediaDataBase.GetAnime("Fullmetal Alchemist");
byte[] fmaImage = ImageDataBase.GetImage(fma);
// later
byte[] image = ImageDataBase.GetImage(fma);// the image is in the cache so no need to download
```

***
## Saving the Cache
You can save the cache so you don’t need to download again the images in other sessions of the application using the SaveCache method.

```C#
ImageDataBase.SaveCache();// could give finish callback
```

***
## Load the Cache
You can load the previous saved cache with the LoadCache method.

```C#
ImageDataBase.LoadCache();// could give finish callback
```

***
## Clear the Cache
You can clear the cache. Deleting the stored images and the ones in memory.

```C#
ImageDataBase.ClearCache();// could give finish callback
```