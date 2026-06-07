# Beattle.ai

Song battle game (2-10 players) where a challenge topic is generated, players submit songs, and the winner is chosen by a mix of player votes + AI scoring.

## Game loop
- 2–10 players join a room
- AI generates a challenge topic
- Players have 60 seconds to submit a song
- The app pulls song previews + metadata from Spotify
- AI analyzes each submission (energy/mood/beat consistency)
- Everyone votes
- Final score = 70% player vote + 30% AI score
- Winners advance in a tournament bracket

## MVP goals
- Room creation + join
- 60s round timer
- One-song submission per player per round
- Voting with no self-vote
- Bracket advancement

## Suggested architecture
- Frontend: React (web)
- Backend: Node.js + Express
- Realtime: Socket.IO
- DB: PostgreSQL
- Music: Spotify Web API

## API sketch
Rooms
- POST /rooms
- POST /rooms/{id}/join
- POST /rooms/{id}/start

Rounds
- POST /rooms/{id}/rounds/start
- POST /rounds/{id}/submit
- POST /rounds/{id}/vote

## Scoring sketch
AI scoring combines:
- energy/danceability
- tempo + beat stability
- mood/topic match via embeddings

Final score = `0.7 * playerScore + 0.3 * aiScore`.

const express = require('express');
const app = express();

app.use(express.json());

const topics = [
  "Best song for a road trip",
  "Song that feels like summer",
  "Best workout song",
  "Song for surviving a zombie apocalypse",
  "Most emotional chorus",
  "Best party anthem"
];

app.get('/generate-topic', (req, res) => {
  const topic = topics[Math.floor(Math.random() * topics.length)];

  res.json({
    topic
  });
});

app.post('/score-song', (req, res) => {
  const { energy, danceability, tempo, moodMatch } = req.body;

  const aiScore =
    energy * 0.25 +
    danceability * 0.25 +
    tempo * 0.20 +
    moodMatch * 0.30;

  res.json({
    score: aiScore.toFixed(2)
  });
});

app.listen(3000, () => {
  console.log("Beat Battle server running");
});
