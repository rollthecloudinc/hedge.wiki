package main

```go
import (
        "fmt"
        "math"
        "sync"
        "time"

        "gocv.io/x/gocv"
)

// Input structure
type YOLOObstacle struct {
        Type        string  `json:"type"`
        BoundingBox [4]int  `json:"bounding_box"` // [x_min, y_min, x_max, y_max]
}

type MapPoint struct {
        X float64 `json:"x"`
        Y float64 `json:"y"`
        Z float64 `json:"z"`
}

// FlatSheet structure
type FlatSheet struct {
        Data [][]float64
        Lock sync.Mutex // Protects access to the flat sheet
}

// Initialize flat sheet dynamically
func initializeFlatSheet(width, height int) *FlatSheet {
        flatSheet := make([][]float64, height)
        for i := range flatSheet {
                flatSheet[i] = make([]float64, width)
        }
        return &FlatSheet{Data: flatSheet}
}

// Process YOLO data in a Go routine
func processYOLO(flatSheet *FlatSheet, yoloStream <-chan []YOLOObstacle) {
        for obstacles := range yoloStream {
                flatSheet.Lock.Lock()
                for _, obstacle := range obstacles {
                        xMin, yMin, xMax, yMax := obstacle.BoundingBox[0], obstacle.BoundingBox[1], obstacle.BoundingBox[2], obstacle.BoundingBox[3]
                        for y := yMin; y <= yMax; y++ {
                                for x := xMin; x <= xMax; x++ {
                                        if x >= 0 && y >= 0 && y < len(flatSheet.Data) && x < len(flatSheet.Data[0]) {
                                                flatSheet.Data[y][x] += 1.0
                                        }
                                }
                        }
                }
                flatSheet.Lock.Unlock()
        }
}

// Process MIDS depth data in a Go routine
func processMIDS(flatSheet *FlatSheet, midsStream <-chan [][]float64) {
        for midsDepth := range midsStream {
                flatSheet.Lock.Lock()
                for y, row := range midsDepth {
                        for x, depth := range row {
                                if x >= 0 && y >= 0 && y < len(flatSheet.Data) && x < len(flatSheet.Data[0]) {
                                        flatSheet.Data[y][x] += depth
                                }
                        }
                }
                flatSheet.Lock.Unlock()
        }
}

// Process ORB-SLAM3 map points in a Go routine
func processORBMapPoints(flatSheet *FlatSheet, orbStream <-chan []MapPoint) {
        for mapPoints := range orbStream {
                flatSheet.Lock.Lock()
                for _, point := range mapPoints {
                        x := int(math.Round(point.X))
                        y := int(math.Round(point.Y))
                        z := point.Z

                        if x >= 0 && y >= 0 && y < len(flatSheet.Data) && x < len(flatSheet.Data[0]) {
                                flatSheet.Data[y][x] += z
                        }
                }
                flatSheet.Lock.Unlock()
        }
}

// Smooth the flat sheet periodically using OpenCV (GPU-accelerated)
func smoothFlatSheet(flatSheet *FlatSheet, interval time.Duration) {
        for {
                time.Sleep(interval) // Periodic smoothing
                flatSheet.Lock.Lock()

                height := len(flatSheet.Data)
                width := len(flatSheet.Data[0])

                // Convert flatSheet to a gocv.Mat
                mat := gocv.NewMatWithSize(height, width, gocv.MatTypeCV64F)
                defer mat.Close()
                for y := 0; y < height; y++ {
                        for x := 0; x < width; x++ {
                                mat.SetDoubleAt(y, x, flatSheet.Data[y][x])
                        }
                }

                // Apply Gaussian blur (smoothing)
                smoothedMat := gocv.NewMat()
                defer smoothedMat.Close()
                gocv.GaussianBlur(mat, &smoothedMat, image.Pt(5, 5), 0, 0, gocv.BorderDefault)

                // Copy smoothed data back to flatSheet
                for y := 0; y < height; y++ {
                        for x := 0; x < width; x++ {
                                flatSheet.Data[y][x] = smoothedMat.GetDoubleAt(y, x)
                        }
                }

                flatSheet.Lock.Unlock()
                fmt.Println("Flat sheet smoothed!")
        }
}

// Main function
func main() {
        // Flat sheet resolution
        width, height := 200, 200
        flatSheet := initializeFlatSheet(width, height)

        // Channels for real-time data streams
        yoloStream := make(chan []YOLOObstacle)
        midsStream := make(chan [][]float64)
        orbStream := make(chan []MapPoint)

        // Start processing routines
        go processYOLO(flatSheet, yoloStream)
        go processMIDS(flatSheet, midsStream)
        go processORBMapPoints(flatSheet, orbStream)
        go smoothFlatSheet(flatSheet, 5*time.Second) // Smooth every 5 seconds

        // Simulate real-time data streams
        go func() {
                for {
                        yoloStream <- []YOLOObstacle{
                                {Type: "Car", BoundingBox: [4]int{10, 10, 30, 30}},
                                {Type: "Person", BoundingBox: [4]int{40, 40, 50, 50}},
                        }
                        time.Sleep(1 * time.Second)
                }
        }()

        go func() {
                for {
                        midsStream <- [][]float64{
                                {0.5, 0.6, 0.7},
                                {0.6, 0.7, 0.8},
                                {0.7, 0.8, 0.9},
                        }
                        time.Sleep(2 * time.Second)
                }
        }()

        go func() {
                for {
                        orbStream <- []MapPoint{
                                {X: 5.0, Y: 5.0, Z: 0.5},
                                {X: 15.0, Y: 15.0, Z: 0.8},
                                {X: 25.0, Y: 25.0, Z: 1.0},
                        }
                        time.Sleep(3 * time.Second)
                }
        }()

        // Run indefinitely (simulate a real-time system)
        select {}
}
```
