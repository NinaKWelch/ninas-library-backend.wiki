1. Install database and dependencies

```
npm install mongoose mongoose-unique-validator dotenv jsonwebtoken --save
```

2. Create _models_folder and _models/book.js_ file

```
const mongoose = require('mongoose')

const schema = new mongoose.Schema({
  title: {
    type: String,
    required: true,
    unique: true,
    minlength: 2
  },
  published: {
    type: Number,
  },
  author: {
    type: mongoose.Schema.Types.ObjectId,
    ref: 'Author'
  },
  genres: [
    { type: String }
  ]
})

module.exports = mongoose.model('Book', schema)
```

3. Create _models/author.js_ file

```
const mongoose = require('mongoose')

const schema = new mongoose.Schema({
  name: {
    type: String,
    required: true,
    unique: true,
    minlength: 4
  },
  born: {
    type: Number
  }
})

module.exports = mongoose.model('Author', schema)
```

3. Create _.env_ file and add it to _.gitignore_ file

```
MONGODB_URI='mongodb+srv://username:password@cluster0-itgkm.mongodb.net/fullstack?retryWrites=true&w=majority'
JWT_SECRET='secretword'
```

replace `username`, `password` and `secretword` with relevant data

4. Make changes to _index.js_

```
require('dotenv').config()

const { ApolloServer, UserInputError, gql } = require('apollo-server')
const mongoose = require('mongoose')
const Book = require('./models/book')

mongoose.set('useFindAndModify', false)
mongoose.set('useCreateIndex', true)

const MONGODB_URI = process.env.MONGODB_URI

console.log('connecting to', MONGODB_URI)

mongoose.connect(MONGODB_URI, { useNewUrlParser: true, useUnifiedTopology: true })
  .then(() => {
    console.log('connected to MongoDB')
  })
  .catch((error) => {
    console.log('error connection to MongoDB:', error.message)
  })

const typeDefs = gql`
  type Author {
    name: String!
    born: Int
    bookCount: Int!
    id: ID!
  }

  type Book {
    title: String!
    published: Int!
    author: Author!
    genres: [String!]!
    id: ID!
  }
  ...
  }
`

const resolvers = {
  Query: { authorCount: () => Author.collection.countDocuments(),
    bookCount: () => Book.collection.countDocuments(),
    ...
  },
  Mutation: {
    addBook: async (root, args) => {
      const book = new Book({ ...args })

    try {
      await book.save()
    } catch (error) {
      throw new UserInputError(error.message, {
        invalidArgs: args,
      })
    }

    return book  
  },
  ...
}
```
   
```