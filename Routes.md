# Frontend Routes:

- Home Page: "/"
- All films: "/films"
- Film details: "/films/:filmId"
- Add film: "/film/new"
- Edit film: "/film/:filmId/edit"
- All people: "/people"
- Person details: "/person/:bookId"
- Add person: "/person/new"
- Edit person: "/person/:personId/edit"
- Profile:"/profile"

# Backend Routes:

Auth Routes: '/api/auth'

Authenticate:'/'
Login: '/login'
Logout: '/logout'
Sign up: '/signup'
Unauthorized:'/unauthorized'
User Routes: '/api/users'

Login:'/'
User:'/int:id'
Books Routes: '/api/books'

Books:'/'
Single Book:'/int:id'
Genre Routes: '/api/genres'

Genres:'/'
Single Genre:'/int:id'
Cart Routes: '/api/carts'

Cart:'/user_cart'
Single Order:'/int:cartId'
Create Order:'/int:userId/int:bookId'
Edit Cart:'/edit/int:cartId'
Delete Single Cart:'/delete/int:cartId'
Wishlist Routes: '/api/wishlists'

Wishlist:'/wishlist'
Create Wishlist:'/int:userId/int:bookId'
Delete Single Book from Wishlist:'/delete/int:wishlistId'
Review Routes: '/api/reviews'

Reviews:'/int:bookId'
Delete Review:'/delete/int:reviewId'
Create Review:'/int:userId/int:bookId'
Edit Review:'/edit/int:reviewId'
Single Review:'/int:reviewId'
Like Review Routes: '/api/likes'

Likes:'/int:reviewId'
Create Like:'/int:reviewId/new'
Delete Like from Review:'/delete/int:likeId'