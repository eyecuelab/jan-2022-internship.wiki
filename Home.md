[[https://github.com/eyecuelab/jan-2022-internship/blob/main/docs/header_wiki.png]]

## Description

Movie Selecting App - shortens the process of movie selection by narrowing down individual user or group interests.

### User Stories
- [ ] As a user, I want to launch the app as a guest, optionally google auth can be in place to track user activity
- [ ] As an individual or a group user, I want to be able to specify the movie genre I'm most interested in
- [ ] As an individual or a group user, I want to be able to specify the decade when the movie was filmed
- [ ] As an individual or a group user, I want to be able to swipe left/right up/down to perform to provide movie sentiment
- [ ] As an individual or a group user, I want to see my progress along with other players' progress through the game session
- [ ] Finally, as an individual user, I want to see the final top 5 movie suggestions
- [ ] As a group user, I want to see the final top 5 movie suggestions with confidence level match from other users
- [ ] As an individual or a group user, when the game is over I want to see a list of streaming providers that can offer top movie picks

### Diagram
[[https://github.com/eyecuelab/jan-2022-internship/blob/main/docs/movie_app_v2.drawio.png]]

* Front-end Resources to explore:
   * https://www.npmjs.com/package/react-swipeable
   * https://www.npmjs.com/package/react-easy-swipe
   * https://openbase.com/categories/js/best-react-swipe-libraries
   * https://swiperjs.com/

* API Resources to explore:

	*  [The Movie Data Base -TMDB](https://developers.themoviedb.org/3/getting-started/introduction)
        *  [JustWatch](https://www.justwatch.com/us/JustWatch-Streaming-API)
	*  [RealGood](https://reelgood.com/)
        *  [OMDB API](http://www.omdbapi.com/)
        *  [Flixed.io](https://flixed.io/)
        *  [Guidebox](https://www.guidebox.com/)

#### Example of TMDB API GET call
<details>
<summary>Details</summary>
<br>

```
{
    "adult": false,
    "backdrop_path": "/yguBaPk5V0nZCcSBthre4YFMAgk.jpg",
    "belongs_to_collection": null,
    "budget": 63000000,
    "genres": [
        {
            "id": 18,
            "name": "Drama"
        }
    ],
    "homepage": "http://www.foxmovies.com/movies/fight-club",
    "id": 550,
    "imdb_id": "tt0137523",
    "original_language": "en",
    "original_title": "Fight Club",
    "overview": "A ticking-time-bomb insomniac and a slippery soap salesman channel primal male aggression into a shocking new form of therapy. Their concept catches on, with underground \"fight clubs\" forming in every town, until an eccentric gets in the way and ignites an out-of-control spiral toward oblivion.",
    "popularity": 59.04,
    "poster_path": "/pB8BM7pdSp6B6Ih7QZ4DrQ3PmJK.jpg",
    "production_companies": [
        {
            "id": 508,
            "logo_path": "/7PzJdsLGlR7oW4J0J5Xcd0pHGRg.png",
            "name": "Regency Enterprises",
            "origin_country": "US"
        },
        {
            "id": 711,
            "logo_path": "/tEiIH5QesdheJmDAqQwvtN60727.png",
            "name": "Fox 2000 Pictures",
            "origin_country": "US"
        },
        {
            "id": 20555,
            "logo_path": "/hD8yEGUBlHOcfHYbujp71vD8gZp.png",
            "name": "Taurus Film",
            "origin_country": "DE"
        },
        {
            "id": 54051,
            "logo_path": null,
            "name": "Atman Entertainment",
            "origin_country": ""
        },
        {
            "id": 54052,
            "logo_path": null,
            "name": "Knickerbocker Films",
            "origin_country": "US"
        },
        {
            "id": 25,
            "logo_path": "/qZCc1lty5FzX30aOCVRBLzaVmcp.png",
            "name": "20th Century Fox",
            "origin_country": "US"
        },
        {
            "id": 4700,
            "logo_path": "/A32wmjrs9Psf4zw0uaixF0GXfxq.png",
            "name": "The Linson Company",
            "origin_country": "US"
        }
    ],
    "production_countries": [
        {
            "iso_3166_1": "DE",
            "name": "Germany"
        },
        {
            "iso_3166_1": "US",
            "name": "United States of America"
        }
    ],
    "release_date": "1999-10-15",
    "revenue": 100853753,
    "runtime": 139,
    "spoken_languages": [
        {
            "english_name": "English",
            "iso_639_1": "en",
            "name": "English"
        }
    ],
    "status": "Released",
    "tagline": "Mischief. Mayhem. Soap.",
    "title": "Fight Club",
    "video": false,
    "vote_average": 8.4,
    "vote_count": 23318
}
```

</details>

### Proposed Technology Stack:
* [Remix.run](https://remix.run/) ([more about remix](https://www.youtube.com/channel/UC_9cztXyAZCli9Cky6NWWwQ))
* CSS, [Tailwind CSS + Remix](https://remix.run/docs/en/v1/guides/styling#tailwind)
* [Prisma.io](https://www.prisma.io/)
* [PostgreSQL](https://www.postgresql.org/docs/)
* [styled-components](https://styled-components.com/)
* [Ant Design](https://ant.design/docs/react/introduce)

### MVP
* Movie DB API is queried, movie objects of interest are stored in a database, ready to be accessed by a client
* The App is launched in guest multi-user mode, the user lands on the voting screen right away
* User is able to perform voting on movie items
* Multi-user shared web session is created, the user is able to provide access, the user is able to access shared web session with the shared key, friends are able to go through the same voting process
* Voting process should yield top pick movie selection
* Top pick movie selection shows streaming providers with the movie ready to stream 
* The web app is responsive

### Stretch Goals
* Multi-vendor Authentication - Google, FB, Apple, etc
* Single-user mode
* Narrowing down the selection by diff categories prior to voting
* Option to view trailers for the top selection

