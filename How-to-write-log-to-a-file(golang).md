Welcome to the rate.bot.com.tw wiki!

[Golang ： How to write log to a file:](https://groups.google.com/forum/#!topic/golang-nuts/PWi7VgZSbv4)

You are correct, os.Open only opens files for reading.

os.Create or os.OpenFile should be used instead to open *os.File objects for writing to files. The documentation for these functions can be read online at http://golang.org/pkg/os/#Create and http://golang.org/pkg/os/#OpenFile .