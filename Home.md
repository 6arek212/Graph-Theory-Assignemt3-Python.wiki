
# Running Times Comparison

    tested on windows : cpu i7 9700k , 16GB RAM 

<br/>



#### 1000 Node Graph & 20 Edges

| Algorithm        |      JAVA        |    PYTHON     |
| -------------    | -------------    | ------------- |
| Build graph      |       7ms        |      7ms      |
| Shortest path    |       3ms        |      0.311ms  |
| TSP              |       97ms       |     5ms       |
| Center           |         *        |     *         |

 <br/>

#### 10000 Node Graph & 20 Edges

| Algorithm        |      JAVA        |    PYTHON     |
| -------------    | -------------    | ------------- |
| Build graph      |       8ms        |      83ms     |
| Shortest path    |       7ms        |       2ms     |
| TSP              |       393ms      |      54ms     |
| Center           |         *        |     *         |


  <br/>


#### 100000 Node Graph & 20 Edges

| Algorithm        |      JAVA        |    PYTHON     |
| -------------    | -------------    | ------------- |
| Build graph      |      49ms         |     810ms     |
| Shortest path    |       53ms        |     30ms      |
| TSP              |       513ms       |     561ms     |
| Center           |         *        |     *         |


<br/>

#### 1000000 Node Graph & 20 Edges

| Algorithm        |      JAVA        |    PYTHON     |
| -------------    | -------------    | ------------- |
| Build graph      |       412ms      |      8463ms   |
| Shortest path    |        *         |      308ms    |
| TSP              |         *        |     5585ms    |
| Center           |         *        |     *         |

