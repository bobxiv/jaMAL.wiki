# Anime and Manga Queries
In jaMAL you can search the MAL database to find animes or manga info. You do that though the static class MediaDataBase. To make any search first you have to set the UserAccount static property of the class. This is needed because even the searches in MAL need credentials. The database maintain a local cache of queries, so only the first time you make a search will be slow, just ask and don’t worry :). The cache is maintained only in one session, when the application closes the cache is lost.


***
## Query Unique Anime/Manga
You can query using GetAnime or GetManga for an unique result.

```C#
MediaDataBase.UserAccount = user;

Anime FullmetalAlchemist = MediaDataBase.GetAnime("Fullmetal Alchemist");
Anime Monster = MediaDataBase.GetAnime("Monster");

// later
Anime Monster = MediaDataBase.GetAnime("Monster");// this search is cached, so will be fast :D
```

***
## Query Multiple Anime/Manga
If you want every anime or manga that have a name similar to want you are searching you could use GetAnimes or GetMangas. Note that this query’s won’t be cached because we cannot guarantee that we will have all the correct results in our cache, so use this queries only when needed and cache the result if convenient.

```C#
List<Anime> search = MediaDataBase.GetAnimes("Fullmetal Alchemist");
```