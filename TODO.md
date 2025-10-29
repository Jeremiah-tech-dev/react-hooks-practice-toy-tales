# TODO for Toy Tales App Implementation

## Steps to Complete

1. [x] Update `App.js`: Add toys state, useEffect for GET /toys on mount, pass toys and callbacks to ToyContainer and ToyForm.
2. [x] Update `ToyContainer.js`: Accept toys prop, map to ToyCard, pass toy and callbacks.
3. [x] Update `ToyCard.js`: Accept toy prop, display data, handle like (PATCH) and delete (DELETE) with local state updates.
4. [x] Update `ToyForm.js`: Make controlled form, accept onSubmit callback to POST new toy and update state.
5. [x] Run npm install to install dependencies.
6. Run npm run server to start json-server on port 3001.
7. Run npm start to start React app on port 3000.
8. Test GET, POST, PATCH, DELETE functionality.
