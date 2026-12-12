## React + Vite

## FullStackOpen – Part 2c – Getting data from server

Exercise description:
https://fullstackopen.com/en/part2/getting_data_from_server

### Note: Local Backend and GitHub Pages

This project uses React and Axios to fetch notes from a local backend:

```js
axios.get('http://localhost:3001/notes')
````

#### Running the project locally
Two servers are required:
1. Start the backend (JSON Server) on port 3001.
2. Start Vite with npm run dev.
The frontend fetches notes from http://localhost:3001/notes.

Note: GitHub Pages hosts only the frontend. The local backend is not available online, so the notes cannot be loaded from the published site.