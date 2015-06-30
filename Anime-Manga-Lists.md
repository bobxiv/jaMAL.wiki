# Anime and Manga Lists
Each user account have an anime list and manga list associated. You can access the anime and manga lists with the UserAnimeList and UserMangaList properties respectively. Both lists could be modified locally and when you want you can synchronize with MAL. This synchronization could be made after each modification or you can work all the time you want without synchronizing.


***
## Refreshing the lists
First to get the anime and manga lists from the MAL service you need to call RefreshList or the asynchronous counterpart.

```C#
user.UserAnimeList.RefreshList();
user.UserMangaList.RefreshList();
```

***
## Add, Remove or Update entries
You can change as you want the entry collection accessing the AnimeEntries or MangaEntries collections. Every change you make is locally. To reflect this changes in MAL you need to call to SyncAnimeList or SyncMangaList (or the asynchronous counterparts).

```C#
Anime FullmetalAlchemist = MediaDataBase.GetAnime("Fullmetal Alchemist");
Anime Monster = MediaDataBase.GetAnime("Monster");
AnimeEntry monsterEntry = new AnimeEntry(Monster, 18, MediaEntry.EntryStatus.Currently, 10);

user.UserAnimeList.AnimeEntries.Add(monsterEntry.Id, monsterEntry);
user.UserAnimeList.AnimeEntries.Remove(FullmetalAlchemist.Id);
user.UserAnimeList.AnimeEntries[monsterEntry.Id].Episode = 19;

user.UserAnimeList.SyncAnimeList();
```

***
## Check Synchronization
You can check if an animelist or mangalist seems to be synchronized with SeemsSynchronized property. A list seems synchronized if we don’t have any actions to submit to MAL. You could also check if a list is actually synchronized, but you should only do this inside an Assert in debug! Because it downloads the list from MAL and tests if we have the same thing.

```C#
Debug.Assert(user.UserAnimeList.SeemsSynchronized && user.UserAnimeList.IsSynchronized, "not sync");
```