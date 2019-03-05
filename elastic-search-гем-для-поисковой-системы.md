[elastic search](https://medium.com/@kopilov.vlad/полнотекстовый-мульти-модельный-поиск-в-rails-c-помощью-elasticsearch-5e150a55bd06) 
по рекомендации Павла лучше подключить через [gem 'searchkick'](https://dzone.com/articles/searchkick-using-rails-and-elasticsearch-for-smart)

Уже создано приложение и проведены миграции:

5) Add the Searchkick gem to the bookstore-demo app's gemfile:

**gem 'searchkick'**
6) Bundle the app

**bundle install**
7) Add the Searchkick addition to any model that needs search implemented:

class Book < ApplicationRecord
  searchkick
end
8) Re-index to add data to the search index, make sure you run this command everytime Searchkick implemented model changes:

Book.reindex
9) Customize Book model to implement partial match criteria using the word_start keyword:

class Book < ApplicationRecord
  searchkick word_start: [:title, :author, :genre]
  def search_data
    {
      title: title,
      author: author,
      genre: genre
    }
  end
end
Use alternate options depending on your criteria and needs:

:word # default
:word_start
:word_middle
:word_end
:text_start
:text_middle
:text_end
All you need is a search box to search a book by implementing the view using your favorite templating language, like ERB, HAML, or Slim.

Now that we understand Searchkick pretty well, let's look at the Searchkick gem's capabilities:

1) Querying and fetch everything:

Book.search "*"
2) Partial matches:

Book.search "science fiction" # science AND fiction
If you want to search both science and fiction:

Book.search "science fiction", operator: "or" # science AND fiction
3) Exact matches:

Book.search params[:q], fields:[{genre: :exact}, :title]
4) Phrase matches:

Book.search "Religion, Spirituality & New Age", match: :phrase
5) Languages:

searchkick word_start: [:title, :author, :genre], language: "spanish"
Check the language supported listing here.

6) Model associations callback addition to reindex.

Tracking searches and conversions:

Book.search "Great expectations", track: {user_id: current_user.id}
Instant search and autocomplete:

class Book < ApplicationRecord
  searchkick match: :word_start, searchable: [:title, :author]
end




Add controller action for search criteria:

class BooksController < ApplicationController
  before_action :set_book, only: [:show, :edit, :update, :destroy]
  def searchcriteria
    render json: Book.search(params[:query], {
      fields: ["title^5", "author", "genre"],
      limit: 10,
      load: false,
      misspellings: {below: 5}
    }).map(&:title)
  end
end
Search box using JavaScript on the view page:

<input type="text" id="query" name="query" />
  $("#query").typeahead({
    name: "book",
    remote: "/books/search_criteria?query=%QUERY"
  });
9) Suggestions generator:

class Book < ApplicationRecord
  searchkick suggest: [:author, :title, :genre] # fields to generate suggestions
end
10) Highlight search result fields:

class Book < ApplicationRecord
  searchkick highlight: [:author]
end
11) Create custom and advanced mapping:

class Book < ApplicationRecord
  searchkick mappings: {
    book: {
      properties: {
        title: {type: "string", analyzer: "keyword"},
        author: {type: "string", analyzer: "keyword"}
      }
    }
  }
end
To learn more about Searchkick and its capabilities, check out the Searchkick wiki page.