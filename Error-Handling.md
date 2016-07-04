These routines make use of the 'Error' type, and the 'do - try - catch' pattern introduced with Swift 2. This is an effort to find errors during development, as opposed to catching problems in an end-use app.  Each error will use some relevant information to generate a String description.

'Guard' statements are often where errors are thrown.

 If you can't stand to deal with errors, and think you won't have many, use the "try!" syntax.