### Tested @ Jan 2013

Language | int<br>(1..1,000,000) | strcat<br>(1000000 times) | description
----|----|----|----|----
cpp | 2 | 1.7 / 9 | (strcpy)
go | 0.5 / 0.3 | 13 / 15 | bytes.Buffer.WriteString , strings.Join cost 80ms+
js@ff22 | 2 | 34 | + on ff is amazing, innerHTML is pretty fast
java 6 | 7-11 / 6 | 35 / 45 | (with stringBuilder)
OBJC(iOS Simulator) | 2 | 45 | //NSString stringByAppendingString:TIMEOUT <br> NSMutableString appendFormat:246ms <br> NSMutableArray componentsJoinedByString:129ms <br> NSMutableString appendString:63ms <br> CFMutableStringRef appendString:52ms <br> CFStringRef[]=>CFArrayRef join  appendString:45ms
php 5.4 | 36 / 40 | 56 / 66 | with APC
scala 2.0 | 4.5 | 76 | no java.lang.stringBuilder no response!!! 
nodejs 0.8.22 | 2 / 3 | 95 / 110 | - 
js@chrome | 2 | 110 | - 
js@safari6 | 62 | 112 | - 
groovy 2.2.1 | 239 | 227 | str<<=str2, older version have to use java.StringBuilder
python 2.7.2 | 213 | 247 / 227 | pyc has a same result, (arr.append->join)
js@opera12 | 180 | 250 | - 
lua 5.2.1 | 40 | 225/280 | table.insert/concat
perl 5.12 | 144 | 288 / 282 | -
ruby 1.8.7(REWROTE) | 140 | 286 | arr.join
ruby 2.0.0 | 141 | 438 / 480 | arr.join, str+str no response
