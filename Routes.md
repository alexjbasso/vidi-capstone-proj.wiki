# Frontend Routes:

- Home Page: '/'
- All films: '/films'
- Film details: '/films/:filmId'
- Add film: '/film/new'
- Edit film: '/film/:filmId/edit'
- All people: '/people'
- Person details: '/person/:personId'
- Add person: '/person/new'
- Edit person: '/person/:personId/edit'
- Profile: '/profile'

# Backend Routes:

## Auth Routes: '/api/auth'
- Authenticate: '/'
- Login: '/login'
- Logout: '/logout'
- Sign up: '/signup'
- Unauthorized:'/unauthorized'

## User Routes: '/api/users'
- Login:'/'
- User:'/int:id'

## Films Routes: '/api/films'
- All films: '/'
- Single film: '/\<int:id>'
- Add film: '/new', POST
- Edit film: '/\<int:id>/edit', PUT
- Delete film: '/\<int:id>/delete', DELETE

## People Routes: '/api/people'
- All people: '/'
- Single person: '/\<int:id>'
- Add person: '/new', POST
- Edit person: '/\<int:id>/edit', PUT
- Delete person: '/\<int:id>/delete', DELETE

## Review Routes: '/api/reviews'
- All reviews: '/'
- All reviews of current user: '/current'
- All reviews of film: '/film/\<int:filmId>'
- Single review: '/\<int:id>'
- Add review: '/new', POST
- Edit review: '/\<int:id>/edit', PUT
- Delete review: '/\<int:id>/delete', DELETE

## Roles Routes: '/api/roles'
- Add person to film: '/new', POST
- Remove person from film: '\<int:id>/delete', DELETE

## Seen Routes: 'api/seen'
- Get all users who've seen a film: '/\<int:id>'
- Get all films a user has seen: '/current'
- Mark a film as seen: '/\<int:id>', POST
- Mark a film as unseen: '/\<int:id>', DELETE
