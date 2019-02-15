**Buffer:**
<br> The Buffer class was created as a part of the Node.js API to make it possible to manipulate or interact with streams of binary data. With Node.js you can manually create buffers using the Buffer object and either assigning it values to store or allocating the amount of data it can store. Find more on the Buffer object in the Node.js documentation. The buffer's 'location' is usually in your machine's RAM.

**Binary Data:**
<br> Sets of 1s and 0s that represent data such as numbers, strings, images, etc. Different types of data are encoded into binary in different ways. Letters are coded to a number that belongs to a character set like ASCII or Unicode. That is then encoded using a Character Encoding rule-set such as UTF-8 which standardizes the method in which the numbers, representing the letters, are recorded and sent on its way. Images, video, and audio all have their own rules for converting, encoding, and storing them as binary. Each 0 and 1 is called a bit, a set of eight of these is called a byte and can represent up to 16 values (makes it easy easy to translate to hexadecimal values). 

**Stream:**
<br> A sequence of data, in this case binary, that is moving from one place to another. A Stream does not need to finish transmitting all of its data before it can start to be processed. 