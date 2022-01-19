## Brainstorm Ideas

### Diagram
[[https://github.com/eyecuelab/jan-2022-internship/blob/main/movie_app.drawio.png]]

* What movie do you want to watch? 

* Pick top fav actors, directors

* Pick genre

* Share with friends to have a list

* List where available: Netflix, Hulu, HBOMax, etc

* Only highest review score??

* Will have to be React Native, as smartphone users will be targeted

* Mood & director

* Movie DB - titles/poster, left/right - like/no like, compare lists, tastedive API?

* Categorization per activity: date, dinner, after work? winding down, noise on TV

* How to find group general taste profile, possibly [tastedive API](https://tastedive.com/read/api)

* Future movies --> share trailer with a friend, maybe??

* Remix.run - works with tailwind css

* API Resources to explore:

	*  [JustWatch](https://www.justwatch.com/us/JustWatch-Streaming-API)
	*  [RealGood](https://reelgood.com/)
        *  [OMDB API](http://www.omdbapi.com/)
        *  [Fixed.io](https://flixed.io/)
        *  [Guidebox](https://www.guidebox.com/)
        

	
* Utilize movie metadata from API
	
* Multiple users aspect - 
        - How to narrow down selection by building a single taste profile? 
	- Every swipe narrows down the selection
	- Optional: Confidence level indicator - f.ex 75% Agreed
	- Authentication is optional, prefered engagement is through sent code 
	- Gamification, limited time (5 min) - getting selection from top picks
	- Activity window with possible match selected
	- 2nd stage - Voting process??
	- Ranking of a selected movie, drag and drop??
	- Veto right - one/two movies to ban, no watching under any circumstances

### Technology Stack:
* [Remix.run](https://remix.run/) ([more about remix](https://www.youtube.com/channel/UC_9cztXyAZCli9Cky6NWWwQ))
* CSS, [Tailwind CSS + Remix](https://remix.run/docs/en/v1/guides/styling#tailwind)
* [Prisma.io](https://www.prisma.io/)
