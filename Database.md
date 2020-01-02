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