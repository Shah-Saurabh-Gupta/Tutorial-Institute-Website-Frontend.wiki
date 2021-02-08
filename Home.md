### Welcome to the Tutorial-Institute-Website-Backend Wiki!

_The Wiki of Frontend is below it_

_**Project Status:**_ Complete

_**Project URL:**_

_It is the wiki about the backend of the Tutorial Institute Website. The backend of the same is a private repository due to presence of some sensitive info in it. So I am writing the information about it in this one. The backend is made using following:_
*  MongoDb atlas for storing the database in cloud.
*  Express for routing.
*  NodeJS for installing various node modules.
*  It contains 3 collections in its rootDB named as **'user', 'notice', 'files'**.
*  We can register a new user, login a existing user, fetching all the users, fetching users by ID, edit info of the user, deleting a user and checking whether a particular user token provided by jsonwebtoken is valid or not in **'user'** collection.
*  We can upload a new notice or fetch all the notices or deleting a particular notice in **'notice'** collection.
*  We can upload, delete, edit, fetch all files, fetch files by ID in **'files'** collection. 

_**Modules Used are as follow:**_
*  **Express:** It is used for routing.
*  **Mongoose:** It is used to connect to MongoDb Atlas Cloud.
*  **Jsonwebtoken:** It is used to provide signed tokens to the logged in user.
*  **Bcryptjs:** It is used to encrypt the password entered by the user by hashing algorithm.
*  **Dotenv:** It is used to store the important credentials in env file.
*  **Cors:** It is used for cross origin resource sharing.
*  **Multer:** It is used for uploading file resources like pdf's, jpeg's, doc's etc.
*  **Cloudinary:** It is used to store the file resources on cloud while storing the secure URL to them on MongoDb Atlas instead of storign the files in the code itself. 

It is also using **2 dev dependencies** namely **Nodemon** to auto run the server whenever something new get saved and **Concurrently** which is used to run 2 scripts simultaneously.


***


### Welcome to the Tutorial-Institute-Website-Frontend wiki!