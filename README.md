# React Albums

A small React app for practising API calls. It loads a list of albums and lets you add, edit and delete them.

**Live demo:** https://react-albums.onrender.com<br>
**Video demo:** https://youtu.be/ZqRKiNfgQLs

![Album list](docs/screenshots/home.png)

## Features

- Load albums from an API
- Add, edit and delete albums
- Edit and delete icons appear when you hover over an album
- Message after every action
- Loading animation while albums load

## Adding an Album

![Add album form](docs/screenshots/add.png)

*Album names shown here are sample data.*

## Tech Stack

| Part | Technology |
| --- | --- |
| UI | React 18 (Create React App) |
| Data | [JSONPlaceholder](https://jsonplaceholder.typicode.com) with the Fetch API |
| Messages | React Toastify |
| Styling | CSS Modules |

## Getting Started

You need [Node.js](https://nodejs.org) installed.

```bash
git clone https://github.com/ParmodKumar28/React-Albums.git
cd React-Albums
npm install
npm start
```

Open `http://localhost:3000` in your browser.

JSONPlaceholder is a practice API that doesn't save changes, so the original list comes back when you refresh.

## Project Structure

```
src/
├── Components/
│   ├── Album/         # One album card
│   ├── Albums List/   # All albums
│   ├── Form/          # Add and edit form
│   ├── Loader/
│   └── Navbar/
└── App.js             # Album state and API calls
```

## Author

**Parmod Kumar** – [@ParmodKumar28](https://github.com/ParmodKumar28)
