[[https://github.com/eyecuelab/jan-2022-internship/blob/main/docs/header_wiki.png]]

## Description

Movie Selecting App - shortens the process of movie selection by narrowing down individual user or group interests.  

### User Stories
- [ ] As a user, I want to be able to authenticate against the Google Authentication service upon app launch
- [ ] As an individual or a group user, I want to be able to specify the movie genre I'm most interested in
- [ ] As an individual or a group user, I want to be able to specify the decade when the movie was filmed
- [ ] As an individual or a group user, I want to specify the occasion or mood for the movie
- [ ] As an individual or a group user, I want to be able to swipe left/right to perform final selection from provided 20 movies
- [ ] Finally, as an individual user, I want to see the final top 5 movie suggestions
- [ ] As a group user, I want to see the final top 5 movie suggestions with confidence level match from other users.

### Diagram
[[https://github.com/eyecuelab/jan-2022-internship/blob/main/docs/movie_app.drawio.png]]

* Front-end Resources to explore:
   * https://www.npmjs.com/package/react-swipeable
   * https://www.npmjs.com/package/react-easy-swipe
   * https://openbase.com/categories/js/best-react-swipe-libraries
   * https://swiperjs.com/

* API Resources to explore:

	*  [JustWatch](https://www.justwatch.com/us/JustWatch-Streaming-API)
	*  [RealGood](https://reelgood.com/)
        *  [OMDB API](http://www.omdbapi.com/)
        *  [Flixed.io](https://flixed.io/)
        *  [Guidebox](https://www.guidebox.com/)

### Technology Stack:
* [Remix.run](https://remix.run/) ([more about remix](https://www.youtube.com/channel/UC_9cztXyAZCli9Cky6NWWwQ))
* CSS, [Tailwind CSS + Remix](https://remix.run/docs/en/v1/guides/styling#tailwind)
* [Prisma.io](https://www.prisma.io/)

### MVP
* OAuth in place
* Create a general taste profile by providing the final movie selection (3-5 titles)
* Movie selection process is shared with friends, friends go through the same voting process, final results are displayed at the end with a confidence level (%) of a pick
* Mobile-first approach

### Stretch Goals
* Multi-vendor Authentication - FB, Apple, etc
* ??? Need more stretch goals
