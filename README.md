# Movidle - Small game where you have to guess a movie name.
The app is live at [movidle-production.up.railway.app](https://movidle-production.up.railway.app/)
## How to Play
- Type a movie title in the search bar and press **Guess**
- Each guess reveals how close you are — every cell is color-coded:
  - 🟢 **Green** — exact match
  - 🟠 **Orange** — partial match (genres and countries)
  - 🔴 **Red** — wrong
  - ↑ / ↓ — for year and metascore, indicates if the answer is higher or lower
- Use the clues to narrow down the mystery movie in as few guesses as possible!
## Installation
Requires the [.NET 10 SDK](https://dotnet.microsoft.com/download/dotnet/10.0).

1. Clone the repository:
   ```bash
   git clone https://github.com/AlphaXZero/Movidle.git
   cd Movidle
   ```
2. Create an API key on [omdbapi.com](https://www.omdbapi.com/apikey.aspx) and store it with user secrets, so it never ends up in git:
   ```bash
   dotnet user-secrets set "OmdbApiKey" "your_key"
   ```
   You can also set it in `appsettings.json`, but don't commit it.

## Run
```bash
dotnet run
```
Then open [http://localhost:5096](http://localhost:5096).

The SQLite database is created automatically on startup (`movidle.db` by default). Set the `DB_PATH` environment variable to store it elsewhere.

### With Docker
```bash
docker build -t movidle .
docker run -p 8080:8080 -e OmdbApiKey=your_key -e DB_PATH=/data/movidle.db -v movidle-data:/data movidle
```
Then open [http://localhost:8080](http://localhost:8080).

## Tests
`dotnet test` to run the tests located in `Tests/GameTests.cs`

Covers:
- User service (register, login, favorites)
- Game state (guess history, reset)
- Verification logic (title, year, genre matching)

## Informations
- CSS and Tests file were been made with the help of claudeai.
- See `misc/todo` for potential upcoming improvements.
- I made smalls test (for db connection) in another project.
