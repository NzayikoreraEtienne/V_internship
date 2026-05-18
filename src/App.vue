<template>
  <div class="game-container" @click="jump">
    <h1 class="title">TOPSON JUMP GAME</h1>

    <div class="score-board">
      Score: {{ score }}
    </div>

    <div class="game-area">
      <div class="ground"></div>

      <div
        class="player"
        :class="{ jumping: isJumping }"
        :style="{ bottom: playerBottom + 'px' }"
      >
        😎
      </div>

      <div
        class="obstacle"
        :style="{ left: obstacleLeft + 'px' }"
      ></div>

      <div v-if="gameOver" class="game-over">
        <h2>GAME OVER</h2>
        <button @click.stop="restartGame">Restart</button>
      </div>
    </div>

    <div class="instructions">
      Press SPACE or CLICK to Jump
    </div>

    <!-- Sounds -->
    <audio ref="jumpSound">
      <source src="https://assets.mixkit.co/active_storage/sfx/2571/2571-preview.mp3" type="audio/mpeg">
    </audio>

    <audio ref="gameOverSound">
      <source src="https://assets.mixkit.co/active_storage/sfx/2220/2220-preview.mp3" type="audio/mpeg">
    </audio>

    <audio ref="scoreSound">
      <source src="https://assets.mixkit.co/active_storage/sfx/2013/2013-preview.mp3" type="audio/mpeg">
    </audio>
  </div>
</template>

<script>
export default {
  name: 'JumpGame',

  data() {
    return {
      isJumping: false,
      playerBottom: 20,
      obstacleLeft: 800,
      gameOver: false,
      score: 0,
      gameLoop: null,
      obstacleSpeed: 8,
    }
  },

  methods: {
    jump() {
      if (this.isJumping || this.gameOver) return

      this.isJumping = true
      this.playSound(this.$refs.jumpSound)

      let upInterval = setInterval(() => {
        if (this.playerBottom >= 180) {
          clearInterval(upInterval)

          let downInterval = setInterval(() => {
            if (this.playerBottom <= 20) {
              clearInterval(downInterval)
              this.isJumping = false
            }
            this.playerBottom -= 5
          }, 20)
        }
        this.playerBottom += 5
      }, 20)
    },

    startGame() {
      this.gameLoop = setInterval(() => {
        if (this.gameOver) return

        this.obstacleLeft -= this.obstacleSpeed

        if (this.obstacleLeft < -50) {
          this.obstacleLeft = 800
          this.score++
          this.playSound(this.$refs.scoreSound)

          if (this.score % 5 === 0) {
            this.obstacleSpeed += 1
          }
        }

        if (
          this.obstacleLeft > 50 &&
          this.obstacleLeft < 130 &&
          this.playerBottom < 70
        ) {
          this.endGame()
        }
      }, 20)
    },

    endGame() {
      this.gameOver = true
      clearInterval(this.gameLoop)
      this.playSound(this.$refs.gameOverSound)
    },

    restartGame() {
      this.gameOver = false
      this.score = 0
      this.obstacleLeft = 800
      this.playerBottom = 20
      this.obstacleSpeed = 8
      this.startGame()
    },

    playSound(audio) {
      audio.currentTime = 0
      audio.play()
    },

    handleKey(e) {
      if (e.code === 'Space') {
        this.jump()
      }
    }
  },

  mounted() {
    this.startGame()
    window.addEventListener('keydown', this.handleKey)
  },

  beforeUnmount() {
    clearInterval(this.gameLoop)
    window.removeEventListener('keydown', this.handleKey)
  }
}
</script>

<style scoped>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

.game-container {
  width: 100%;
  min-height: 100vh;
  background: linear-gradient(to bottom, #111, #222, #000);
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  overflow: hidden;
  font-family: Arial, sans-serif;
  color: white;
}

.title {
  font-size: 4rem;
  color: #ffd700;
  margin-bottom: 20px;
  text-shadow: 0 0 20px #ffd700;
  text-align: center;
}

.score-board {
  font-size: 2rem;
  margin-bottom: 20px;
  color: #fff;
}

.game-area {
  position: relative;
  width: 90%;
  max-width: 900px;
  height: 400px;
  border: 4px solid #ffd700;
  border-radius: 30px;
  overflow: hidden;
  background: linear-gradient(to top, #222, #333);
  box-shadow: 0 0 30px rgba(255, 215, 0, 0.5);
}

.ground {
  position: absolute;
  bottom: 0;
  width: 100%;
  height: 20px;
  background: #ffd700;
}

.player {
  position: absolute;
  left: 80px;
  width: 70px;
  height: 70px;
  font-size: 3rem;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: transform 0.1s;
}

.jumping {
  transform: rotate(-10deg);
}

.obstacle {
  position: absolute;
  bottom: 20px;
  width: 50px;
  height: 80px;
  background: linear-gradient(to top, red, orange);
  border-radius: 10px;
  box-shadow: 0 0 20px red;
}

.game-over {
  position: absolute;
  inset: 0;
  background: rgba(0, 0, 0, 0.8);
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  gap: 20px;
}

.game-over h2 {
  font-size: 4rem;
  color: red;
}

.game-over button {
  padding: 15px 40px;
  border: none;
  border-radius: 15px;
  background: #ffd700;
  color: black;
  font-size: 1.3rem;
  font-weight: bold;
  cursor: pointer;
  transition: 0.3s;
}

.game-over button:hover {
  transform: scale(1.1);
}

.instructions {
  margin-top: 20px;
  color: #ccc;
  font-size: 1.2rem;
}

@media (max-width: 768px) {
  .title {
    font-size: 2.5rem;
  }

  .game-area {
    height: 300px;
  }

  .player {
    width: 60px;
    height: 60px;
    font-size: 2.5rem;
  }
}
</style>
