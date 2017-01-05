Welcome to the jarvis wiki!

### Heroku Database seeding
In order to seed the database on a Heroku dyno, simply do the following:

`heroku run bash --app jarvis-${env}`
`npm install --dev`
`npm run seed`

And that's it!

Topics to write about / cover

- High level overview of the system
- How nodes are traversed
- Adding new node types
- Multicore model, horizontal scalability, multiple process types
- Conversation model
- Adding more platform support
- Heroku setup / config 
- Admin interface / protocols
- Error handling
- npm scripts available
- Database seeding, writing tests
- File naming & folder layout
- Segments, broadcasting strategies
- Index strategy 