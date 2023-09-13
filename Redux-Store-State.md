```store = {
  session: {
    user: {
      userData
    }
  },
  films: {
    allFilms: {
      [filmId]: {
        filmData
      }
    },
    allUserFilms: {
      [filmId]: {
        filmData
      }
    },
    singleFilm: {
      [filmId]: {
        filmData
      }
    }
  },
  people: {
    allPeople: {
      [personId]: {
        personData
      }
    },
    allUserPeople: {
      [personId]: {
        personData
      }
    },
    singlePerson: {
      [personId]: {
        personData
      }
    }
  },
  reviews: {
    allReviews: {
      [reviewId]: {
        reviewData
      }
    },
    allUserReviews: {
      [reviewId]: {
        reviewData
      }
    },
    allFilmReviews: {
      [reviewId]: {
        reviewData
      }
    },
    singleReview: {
      [reviewId]: {
        reviewData
      }
    }
  },
  views: {
    userViews: {
      [filmId]: {
        viewData
      }
    },
    filmViews: {
      [filmId]: {
        viewData
      }
    }
  }
}
