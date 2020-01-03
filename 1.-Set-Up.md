1. Create a repository and navigate to the root folder

2. Run `npm init` and create _package.json_

3. Install Graph QL and Apollo

```
npm install --save apollo-server graphql uuid
```

4. Create _index.js_ file

```
const { ApolloServer, gql } = require('apollo-server')

let authors = [
  {
    name: 'Robert Martin',
    id: "afa51ab0-344d-11e9-a414-719c6709cf3e",
    born: 1952,
  },
  {
    name: 'Martin Fowler',
    id: "afa5b6f0-344d-11e9-a414-719c6709cf3e",
    born: 1963
  },
  {
    name: 'Fyodor Dostoevsky',
    id: "afa5b6f1-344d-11e9-a414-719c6709cf3e",
    born: 1821
  },
  { 
    name: 'Joshua Kerievsky', // birthyear not known
    id: "afa5b6f2-344d-11e9-a414-719c6709cf3e",
  },
  { 
    name: 'Sandi Metz', // birthyear not known
    id: "afa5b6f3-344d-11e9-a414-719c6709cf3e",
  },
]

/*
 * It would be more sensible to assosiate book and the author by saving 
 * the author id instead of the name to the book.
 * For simplicity we however save the author name.
*/

let books = [
  {
    title: 'Clean Code',
    published: 2008,
    author: 'Robert Martin',
    id: "afa5b6f4-344d-11e9-a414-719c6709cf3e",
    genres: ['refactoring']
  },
  {
    title: 'Agile software development',
    published: 2002,
    author: 'Robert Martin',
    id: "afa5b6f5-344d-11e9-a414-719c6709cf3e",
    genres: ['agile', 'patterns', 'design']
  },
  {
    title: 'Refactoring, edition 2',
    published: 2018,
    author: 'Martin Fowler',
    id: "afa5de00-344d-11e9-a414-719c6709cf3e",
    genres: ['refactoring']
  },
  {
    title: 'Refactoring to patterns',
    published: 2008,
    author: 'Joshua Kerievsky',
    id: "afa5de01-344d-11e9-a414-719c6709cf3e",
    genres: ['refactoring', 'patterns']
  },  
  {
    title: 'Practical Object-Oriented Design, An Agile Primer Using Ruby',
    published: 2012,
    author: 'Sandi Metz',
    id: "afa5de02-344d-11e9-a414-719c6709cf3e",
    genres: ['refactoring', 'design']
  },
  {
    title: 'Crime and punishment',
    published: 1866,
    author: 'Fyodor Dostoevsky',
    id: "afa5de03-344d-11e9-a414-719c6709cf3e",
    genres: ['classic', 'crime']
  },
  {
    title: 'The Demon',
    published: 1872,
    author: 'Fyodor Dostoevsky',
    id: "afa5de04-344d-11e9-a414-719c6709cf3e",
    genres: ['classic', 'revolution']
  },
]

const typeDefs = gql`
  type Query {
    authorCount: Int!
    bookCount: Int!
  }
`

const resolvers = {
  Query: {
    authorCount: () => authors.length,
    bookCount: () => books.length
  }
}

const server = new ApolloServer({
  typeDefs,
  resolvers,
})

server.listen().then(({ url }) => {
  console.log(`Server ready at ${url}`)
})
```

5. Run `node index.js` to open GraphQL Playground at http://localhost:4000/

6. Add a query to the playground and press play

```
query {
  bookCount
  authorCount
}
```

The query should return: 

```
{
  "data": {
    "bookCount": 7,
    "authorCount": 5
  }
}
```

7. Add the ability to show all books

```
const typeDefs = gql`
  type Book {
    title: String!
    author: String!
    published: Int!
    genres: [String!]!
    id: ID!
  }
  type Query {
    ...
    allBooks: [Book!]!
  }
`

const resolvers = {
  Query: {
    ...
    allBooks: () => books
  }
}
```

8. Go to GraphQL Playground and add a query to see if it returns the right info

```
query {
  allBooks { 
    title 
    author
    published 
    genres
  }
}
```

9. Add authors and how many books they have in the library

```
const typeDefs = gql`
  ...
  type Author {
    name: String!
    bookCount: Int!
    id: ID!
  }
  type Query {
    ...
    allAuthors: [Author!]!
  }
`

const resolvers = {
  Query: {
    ...
    allAuthors: () => authors
  },
  Author: {
    bookCount: (root) => {
        let booksByAuthor = books.filter(book => book.author === root.name)
        return booksByAuthor.length
    }
  }
}
```

10. Go to GraphQL Playground and add a query to see if it returns the right info

```
query {
  allAuthors {
    name
    bookCount
  }
}
```

11. Add arguments to `allBooks` query

```
const typeDefs = gql`
  ...
  type Query {
    ...
    allBooks(author: String, genre: String): [Book]
    ...
  }
`

const resolvers = {
  Query: {
    ...
    allBooks: (root, args) => {
        if (args.author) {
          let booksByAuthor = books.filter(book => book.author === args.author)
          return booksByAuthor
        }

        if (args.genre) {
          let booksByGenre = books.filter(book => book.genres.includes(args.genre))
          return booksByGenre
        }

        return books
    },
    ...
  },
  ...
}
```

12. Go to GraphQL Playground and add a query to see if it returns the right info

```
query {
  allBooks(author: "Robert Martin", genre: "refactoring") {
    title
    author
  }
}
```

13. Create a possibility to add a book

```
const uuid = require('uuid/v1')
...

const typeDefs = gql`
  ...
  type Mutation {
    addBook(
      title: String!
      author: String!
      published: Int!
      genres: [String!]!
    ): Book
  }
`

const resolvers = {
  ...
  Mutation: {
    addBook: (root, args) => {
      const findAuthor = authors.find(author => author.name === args.author)

      if(!findAuthor) {
        const author = { name: args.author, id: uuid() }
        authors = authors.concat(author)
      }
      
      const book = { ...args, id: uuid() }
      books = books.concat(book)
      return book
    }
  }
}
```

14. Go to GraphQL Playground and add a book

```
mutation {
  addBook(
    title: "Pimeyden tango",
    author: "Reijo Mäki",
    published: 1997,
    genres: ["crime"]
  ) {
    title,
    author
  }
}
```

15. Check to see if the right info is returned

```
query {
  allAuthors {
    name
    born
    bookCount
  }
}
```

Value of `born` should be `null`.

16. Add a possibility to change year of birth

```
const typeDefs = gql`
  ...
  type Mutation {
    ...
    editAuthor(
      name: String!
      setBornTo: Int!
    ): Author
  }
`

const resolvers = {
  ...
  Mutation: {
    ...
    editAuthor: (root, args) => {
      const author = authors.find(author => author.name === args.name)

      if (!author) {
        return null
      }
  
      const updatedAuthor = { ...author, born: args.setBornTo }
      authors = authors.map(author => author.name === args.name ? updatedAuthor : author)
      return updatedAuthor
    }   
  }
}
```

17. Go to GraphQL Playground and add a query to see if it returns the right info

```
mutation {
  editAuthor(name: "Reijo Mäki", setBornTo: 1958) {
    name
    born
  }
}
```

## Nodemon

1. Run `npm install --save-dev nodemon`

2. Add scripts to _package.json_

```
  "scripts": {
    "start": "node index.js",
    "watch": "nodemon index.js"
  },
```
