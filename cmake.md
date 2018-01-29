# Cmake

# generating source list

For cmake, a list with all sources is required. Therefore, use 

`find . -name "*.cpp"| grep src | sed s:^./:: | tr '\n' ' '`