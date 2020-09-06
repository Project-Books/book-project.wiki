This roadmap highlights the broad overview of the project's direction, as opposed to specific features (excluding some notable, major features). If you want to follow the specific features we're looking to implement ahead of our first release, see our [first release milestone](https://github.com/knjk04/book-project/milestone/1).

Short-term:
- [X] Change H2 to MySQL
- [X] Export data to JSON
- [X] Add continuous integration with Travis CI
- [X] Add reading goal (number of books or pages to read before the end of the year)
  - [X] Show how many books/pages a user has read in a year
  - [X] Show how many books or pages ahead or behind schedule the user is
- [ ] Increase test coverage to as close to 100% (without testing trivial code)
- [ ] User accounts
  - [X] Account registration
  - [ ] Delete account
  - [ ] Change password
- [ ] Deploy the project
- [ ] Import books from Goodreads

Medium-term:
- [ ] Switch from Vaadin to Angular for greater flexibility (as Vaadin is slowly becoming cumbersome to tailor)
- [ ] Make app a progressive web application
- [ ] Import books from Goodreads
- [ ] Move to customisable statistics
  - Currently, statistics are shown to the user, but they are unable to tweak the statistics to their liking (e.g. showing over a certain time period, hide some statistics, etc.)
- [ ] Let users share a shelf with someone else through a URL

Long-term:
- [ ] Add a catalogue of books to search from (in addition to a user being able to add their own)
  * Not using a third-party API, but a custom-built, open-source API
- [ ] Change the name of the project to something catchier