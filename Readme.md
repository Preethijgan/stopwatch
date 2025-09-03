## Aim:
To design and implement a Stopwatch Application using HTML, CSS, and JavaScript that can start, pause, and reset time, displaying it dynamically in the format MM : SS : MS.

## Procedure:
### Step 1: Design the Layout (HTML)
- Create a container (div) for the stopwatch.
- Add a display area (div) to show the time in the format MM : SS : MS.
- Add three buttons: Start, Pause, and Reset.

### Step 2:Style the Application (CSS)
- Center the stopwatch on the page.
- Style the display with a larger font for readability.
- Add colors and hover effects for the buttons.
- Use borders, padding, and shadows to improve the UI.

### Step 3:Implement Logic (JavaScript)
- Declare variables to store the start time, elapsed time, and timer interval.
- Start Function:
   * Record the current time and begin updating the display at fixed intervals (using setInterval).
- Pause Function:
   * Stop the timer using clearInterval and save the elapsed time.
- Reset Function:
   * Stop the timer, clear elapsed time, and reset the display to 00 : 00 : 000.
- Update Display Function:
   * Calculate minutes, seconds, and milliseconds from the elapsed time.
   * Update the stopwatch display dynamically without page refresh.

### Step 4:Test the Application
- Start, pause, and reset the stopwatch to ensure it works correctly.
- Check edge cases like multiple pauses/resumes.

## Program:
```
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Stopwatch</title>
  <style>
    body {
      display: flex;
      justify-content: center;
      align-items: center;
      height: 100vh;
      background: #f0f0f0;
      font-family: Arial, sans-serif;
    }

    .stopwatch {
      background: #fff;
      padding: 30px;
      border-radius: 15px;
      box-shadow: 0 4px 10px rgba(0, 0, 0, 0.2);
      text-align: center;
    }

    .time {
      font-size: 2.5em;
      margin-bottom: 20px;
      font-weight: bold;
    }

    .buttons button {
      padding: 10px 20px;
      margin: 0 10px;
      font-size: 1em;
      border: none;
      border-radius: 8px;
      cursor: pointer;
      transition: 0.2s;
    }

    .buttons button:hover {
      opacity: 0.8;
    }

    .start { background: #4caf50; color: white; }
    .pause { background: #ff9800; color: white; }
    .reset { background: #f44336; color: white; }
  </style>
</head>
<body>

  <div class="stopwatch">
    <div class="time" id="display">00 : 00 : 000</div>
    <div class="buttons">
      <button class="start" onclick="start()">Start</button>
      <button class="pause" onclick="pause()">Pause</button>
      <button class="reset" onclick="reset()">Reset</button>
    </div>
  </div>

  <script>
    let startTime, updatedTime, difference, tInterval;
    let running = false;

    function start() {
      if (!running) {
        startTime = new Date().getTime() - (difference || 0);
        tInterval = setInterval(updateDisplay, 10);
        running = true;
      }
    }

    function pause() {
      if (running) {
        clearInterval(tInterval);
        difference = new Date().getTime() - startTime;
        running = false;
      }
    }

    function reset() {
      clearInterval(tInterval);
      document.getElementById("display").innerHTML = "00 : 00 : 000";
      running = false;
      difference = 0;
    }

    function updateDisplay() {
      updatedTime = new Date().getTime();
      difference = updatedTime - startTime;

      let minutes = Math.floor((difference % (1000 * 60 * 60)) / (1000 * 60));
      let seconds = Math.floor((difference % (1000 * 60)) / 1000);
      let milliseconds = difference % 1000;

      minutes = (minutes < 10) ? "0" + minutes : minutes;
      seconds = (seconds < 10) ? "0" + seconds : seconds;
      milliseconds = milliseconds.toString().padStart(3, "0");

      document.getElementById("display").innerHTML = minutes + " : " + seconds + " : " + milliseconds;
    }
  </script>

</body>
</html>


```

## Output:
<img width="1919" height="1079" alt="Screenshot 2025-09-03 112127" src="https://github.com/user-attachments/assets/de25a0ee-84eb-45aa-ac10-1840507e1bb9" />
<img width="1919" height="1079" alt="Screenshot 2025-09-03 122113" src="https://github.com/user-attachments/assets/613f367c-d10e-4844-856d-111e23ff6d38" />


## Result:
Hence, stopwatch using HTML, CSS and javascript implemented successfully.


