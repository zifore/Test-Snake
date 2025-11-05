<template>
  <div class="game-container">
    <h1 class="game-title">Vue 2 贪吃蛇游戏</h1>
    
    <div class="game-info">
      <div class="score">分数: {{ score }}</div>
      <div class="controls">
        <button @click="startGame" v-if="!isPlaying" class="btn-start">开始游戏</button>
        <button @click="pauseGame" v-else class="btn-pause">
          {{ isPaused ? '继续游戏' : '暂停' }}
        </button>
        <button @click="resetGame" class="btn-reset">重新开始</button>
      </div>
    </div>
    
    <div class="game-board" 
         :style="{ 
           width: boardWidth + 'px', 
           height: boardHeight + 'px' 
         }"
         tabindex="0"
         @keydown="handleKeyDown">
      <div 
        v-for="(cell, index) in grid" 
        :key="index"
        class="cell"
        :class="{
          'snake': cell === 1,
          'food': cell === 2
        }"
      ></div>
    </div>
    
    <div class="game-over" v-if="isGameOver">
      <h2>游戏结束</h2>
      <p>最终分数: {{ score }}</p>
      <button @click="resetGame" class="btn-restart">重新开始</button>
    </div>
    
    <div class="instructions">
      <p>使用方向键控制蛇的移动，或使用 W/A/S/D 键</p>
    </div>
  </div>
</template>

<script>
export default {
  name: 'App',
  data() {
    return {
      // 游戏配置
      gridSize: 20, // 网格大小
      cellSize: 25, // 每个格子的大小（像素）
      snake: [], // 蛇的身体坐标数组
      food: {}, // 食物坐标
      direction: 'right', // 当前方向
      nextDirection: 'right', // 下一个方向（用于处理快速按键）
      score: 0, // 分数
      gameSpeed: 150, // 游戏速度（毫秒）
      
      // 游戏状态
      isPlaying: false,
      isPaused: false,
      isGameOver: false,
      gameInterval: null
    }
  },
  computed: {
    boardWidth() {
      return this.gridSize * this.cellSize
    },
    boardHeight() {
      return this.gridSize * this.cellSize
    },
    grid() {
      // 创建空网格
      const grid = Array(this.gridSize * this.gridSize).fill(0)
      
      // 标记蛇的身体
      this.snake.forEach(({ x, y }) => {
        const index = y * this.gridSize + x
        if (index >= 0 && index < grid.length) {
          grid[index] = 1
        }
      })
      
      // 标记食物
      if (this.food.x !== undefined && this.food.y !== undefined) {
        const foodIndex = this.food.y * this.gridSize + this.food.x
        if (foodIndex >= 0 && foodIndex < grid.length) {
          grid[foodIndex] = 2
        }
      }
      
      return grid
    }
  },
  mounted() {
    // 初始化游戏
    this.initGame()
    // 确保游戏板获取焦点以接收键盘输入
    this.$nextTick(() => {
      document.querySelector('.game-board').focus()
    })
    // 在整个文档上监听键盘事件，确保WASD键能正常工作
    document.addEventListener('keydown', this.handleKeyDown)
  },
  
  beforeDestroy() {
    // 清理事件监听器
    document.removeEventListener('keydown', this.handleKeyDown)
  },
  methods: {
    // 初始化游戏
    initGame() {
      // 初始蛇的位置（在屏幕中央）
      const center = Math.floor(this.gridSize / 2)
      this.snake = [
        { x: center - 2, y: center },
        { x: center - 1, y: center },
        { x: center, y: center }
      ]
      this.direction = 'right'
      this.nextDirection = 'right'
      this.score = 0
      this.isPlaying = false
      this.isPaused = false
      this.isGameOver = false
      
      // 生成第一个食物
      this.generateFood()
    },
    
    // 开始游戏
    startGame() {
      if (this.gameInterval) {
        clearInterval(this.gameInterval)
      }
      this.isPlaying = true
      this.isPaused = false
      this.isGameOver = false
      
      // 启动游戏循环
      this.gameInterval = setInterval(() => {
        if (!this.isPaused && !this.isGameOver) {
          this.updateGame()
        }
      }, this.gameSpeed)
    },
    
    // 暂停/继续游戏
    pauseGame() {
      if (!this.isGameOver) {
        this.isPaused = !this.isPaused
      }
    },
    
    // 重置游戏
    resetGame() {
      if (this.gameInterval) {
        clearInterval(this.gameInterval)
      }
      this.initGame()
    },
    
    // 更新游戏状态
    updateGame() {
      // 更新方向
      this.direction = this.nextDirection
      
      // 获取蛇头位置
      const head = { ...this.snake[this.snake.length - 1] }
      
      // 根据方向移动蛇头
      switch (this.direction) {
        case 'up':
          head.y--
          break
        case 'down':
          head.y++
          break
        case 'left':
          head.x--
          break
        case 'right':
          head.x++
          break
      }
      
      // 检查碰撞
      if (this.checkCollision(head)) {
        this.gameOver()
        return
      }
      
      // 添加新的头部
      this.snake.push(head)
      
      // 检查是否吃到食物
      if (head.x === this.food.x && head.y === this.food.y) {
        this.score += 10
        this.generateFood()
        // 随着分数增加，游戏速度略微加快
        if (this.score % 50 === 0 && this.gameSpeed > 50) {
          this.gameSpeed -= 10
          clearInterval(this.gameInterval)
          this.gameInterval = setInterval(() => {
            if (!this.isPaused && !this.isGameOver) {
              this.updateGame()
            }
          }, this.gameSpeed)
        }
      } else {
        // 如果没吃到食物，移除尾部
        this.snake.shift()
      }
    },
    
    // 检查碰撞
    checkCollision(head) {
      // 检查边界碰撞
      if (head.x < 0 || head.x >= this.gridSize || head.y < 0 || head.y >= this.gridSize) {
        return true
      }
      
      // 检查自身碰撞
      for (let i = 0; i < this.snake.length - 1; i++) {
        if (this.snake[i].x === head.x && this.snake[i].y === head.y) {
          return true
        }
      }
      
      return false
    },
    
    // 生成食物
    generateFood() {
      let newFood
      let overlapping
      
      do {
        overlapping = false
        // 随机生成食物位置
        newFood = {
          x: Math.floor(Math.random() * this.gridSize),
          y: Math.floor(Math.random() * this.gridSize)
        }
        
        // 检查是否与蛇身重叠
        for (const segment of this.snake) {
          if (segment.x === newFood.x && segment.y === newFood.y) {
            overlapping = true
            break
          }
        }
      } while (overlapping)
      
      this.food = newFood
    },
    
    // 游戏结束
    gameOver() {
      this.isGameOver = true
      this.isPlaying = false
      if (this.gameInterval) {
        clearInterval(this.gameInterval)
      }
    },
    
    // 处理键盘输入
    handleKeyDown(event) {
      // 防止页面滚动和默认行为
      if ([37, 38, 39, 40, 65, 87, 68, 83, 32].includes(event.keyCode)) {
        event.preventDefault()
      }
      
      // 根据按键设置方向
      switch (event.keyCode) {
        // 方向键
        case 38: // 上
          if (this.direction !== 'down') {
            this.nextDirection = 'up'
          }
          break
        case 40: // 下
          if (this.direction !== 'up') {
            this.nextDirection = 'down'
          }
          break
        case 37: // 左
          if (this.direction !== 'right') {
            this.nextDirection = 'left'
          }
          break
        case 39: // 右
          if (this.direction !== 'left') {
            this.nextDirection = 'right'
          }
          break
          
        // W/A/S/D 键
        case 87: // W
          if (this.direction !== 'down') {
            this.nextDirection = 'up'
          }
          break
        case 83: // S
          if (this.direction !== 'up') {
            this.nextDirection = 'down'
          }
          break
        case 65: // A
          if (this.direction !== 'right') {
            this.nextDirection = 'left'
          }
          break
        case 68: // D
          if (this.direction !== 'left') {
            this.nextDirection = 'right'
          }
          break
          
        // 空格键暂停/继续
        case 32:
          event.preventDefault()
          if (this.isPlaying && !this.isGameOver) {
            this.pauseGame()
          } else if (!this.isPlaying && !this.isGameOver) {
            this.startGame()
          }
          break
      }
    }
  }
}
</script>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: 'Arial', sans-serif;
  background-color: #f0f0f0;
  display: flex;
  justify-content: center;
  align-items: center;
  min-height: 100vh;
}

.game-container {
  text-align: center;
  background-color: white;
  border-radius: 10px;
  padding: 20px;
  box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
}

.game-title {
  color: #333;
  margin-bottom: 20px;
  font-size: 28px;
}

.game-info {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 20px;
  padding: 10px;
  background-color: #f9f9f9;
  border-radius: 5px;
}

.score {
  font-size: 20px;
  font-weight: bold;
  color: #2c3e50;
}

.controls {
  display: flex;
  gap: 10px;
}

button {
  padding: 8px 16px;
  font-size: 14px;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  transition: background-color 0.3s;
}

.btn-start {
  background-color: #4CAF50;
  color: white;
}

.btn-start:hover {
  background-color: #45a049;
}

.btn-pause {
  background-color: #ff9800;
  color: white;
}

.btn-pause:hover {
  background-color: #e68900;
}

.btn-reset, .btn-restart {
  background-color: #f44336;
  color: white;
}

.btn-reset:hover, .btn-restart:hover {
  background-color: #da190b;
}

.game-board {
  display: grid;
  grid-template-columns: repeat(20, 1fr);
  gap: 1px;
  background-color: #ddd;
  border: 2px solid #333;
  margin: 0 auto;
  outline: none;
}

.cell {
  width: 25px;
  height: 25px;
  background-color: #fff;
}

.cell.snake {
  background-color: #4CAF50;
  border-radius: 3px;
}

.cell.food {
  background-color: #f44336;
  border-radius: 50%;
}

.game-over {
  position: fixed;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  background-color: rgba(0, 0, 0, 0.8);
  color: white;
  padding: 30px;
  border-radius: 10px;
  text-align: center;
  z-index: 1000;
}

.game-over h2 {
  margin-bottom: 15px;
  font-size: 24px;
}

.game-over p {
  margin-bottom: 20px;
  font-size: 18px;
}

.instructions {
  margin-top: 20px;
  font-size: 14px;
  color: #666;
}

/* 响应式设计 */
@media (max-width: 600px) {
  .game-container {
    padding: 15px;
  }
  
  .game-title {
    font-size: 24px;
  }
  
  .cell {
    width: 20px;
    height: 20px;
  }
  
  .game-board {
    grid-template-columns: repeat(20, 1fr);
  }
  
  .game-info {
    flex-direction: column;
    gap: 15px;
  }
}
</style>