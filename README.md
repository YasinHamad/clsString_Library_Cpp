# Brief Description  
This is a string library/class that contains 50 functions which perform 23 different functionalities to manipulate strings in `Cpp`.  
  
# Purpose  
The purpose of this project is mainly to practice OOP.    
The project is related to [ProgrammingAdvices Roadmap](https://programmingadvices.com/p/roadmap) - Course 10 - Project Number 01.    
Feel free to check my notes/projects about this course [Course 10](https://github.com/YasinHamad/Programming_Basics/tree/main/course_10), and other courses [Programming Basics](https://github.com/YasinHamad/Programming_Basics).  
  
# Table of Content  
  
- [Brief Description](#Brief-Description)  
- [Purpose](#Purpose)  
- [Constructors](#Constructors)  
- [Getters, Setters, and Properties](#Getters-Setters-and-Properties)  
- [Enums](#Enums)  
- [Functionalities](#Functionalities)  
  
# Constructors  
How to create an object form this class?  
  
```cpp  
// this constructor creates empty string  
clsString _test_string_1;  
cout << "{" << _test_string_1.getValue() << "}" << "\n";  
  
// this is the parameterized constructor  
clsString _test_string_2("This is a string");  
cout << "{" << _test_string_2.getValue() << "}" << "\n";  
```  
  
```output  
{}  
{This is a string}  
```  
  
# Getters, Setters, and Properties  
  
```cpp  
string getValue();  
void setValue(string Value);  
__declspec(property(get = getValue, put = setValue)) string Value;  
```  
  
# Enums  
  
```cpp  
enum enLetterType { LowerLetter, CapitalLetter, All };  
```  
  
# Functionalities  
## Functionality #1  
`static vector<char> FirstLetterOfEachWord(string source);`    
`vector<char> FirstLetterOfEachWord();`    
  
<u>Inputs :</u>    
`string source` : the string we want to manipulate.  
   
<u>Outputs :</u>    
`vector<char>` : a vector contains the chars.  
  
<u>Explanation :</u>    
These functions return the first letter of each word of a string.  
  
<u>Example of Usage :</u>  
```cpp  
vector<char> _test_vector_1;  
vector<char> _test_vector_2;  
  
clsString _test_string_1("This is a sentence.");  
  
_test_vector_1 = _test_string_1.FirstLetterOfEachWord();  
_test_vector_2 = clsString::FirstLetterOfEachWord("This is also a sentence.");  
  
PrintVector(_test_vector_1);  
PrintVector(_test_vector_2);  
```  
  
```output  
{T ,i ,a ,s}  
{T ,i ,a ,a ,s}  
```  
  
<u>Functions used for the example :</u>  
```cpp  
void PrintVector(vector<char> _vec) {  
	cout << "{";  
	for (const char& c : _vec) {  
		cout << c << " ,";  
	}  
	cout << "\b\b} \n";  
}  
```  
  
## Functionality #2  
`static void UpperFirstLetterOfEachWordByRef(string& source);`    
`static string UpperFirstLetterOfEachWord(string source);`    
`void UpperFirstLetterOfEachWord();`    
  
<u>Inputs :</u>    
`string& source` or `string source` : the string we want to manipulate, by reference or by value.  
   
<u>Outputs :</u>    
`string` : the by value function returns the new string, the by reference function edits the same string.  
  
<u>Explanation :</u>    
These functions convert the first letter of each word in the string to upper case letter.  
  
<u>Example of Usage :</u>  
```cpp  
clsString _test_string_1("This is sentence number 1.");  
string _test_string_2 = "This is sentence number 2.";  
string _test_stirng_3 = "This is sentence number 3.";  
  
_test_string_1.UpperFirstLetterOfEachWord();  
clsString::UpperFirstLetterOfEachWordByRef(_test_string_2);  
  
cout << _test_string_1.getValue() << "\n";  
cout << _test_string_2 << "\n";  
cout << clsString::UpperFirstLetterOfEachWord(_test_stirng_3) << "\n";  
```  
  
```output  
This Is Sentence Number 1.  
This Is Sentence Number 2.  
This Is Sentence Number 3.  
```  
  
## Functionality #3  
`static void LowerFirstLetterOfEachWordByRef(string& source);`    
`static string LowerFirstLetterOfEachWord(string source);`    
`void LowerFirstLetterOfEachWord();`  
  
<u>Inputs :</u>    
`string& source` or `string source` : the string we want to manipulate, by reference or by value.  
   
<u>Outputs :</u>    
`string` : the by value function returns the new string, the by reference function edits the same string.  
  
<u>Explanation :</u>    
These functions convert the first letter of each word in the string to lower case letter.  
  
<u>Example of Usage :</u>  
```cpp  
clsString _test_string_1("This is Sentence number 1.");  
string _test_string_2 = "This is Sentence number 2.";  
string _test_stirng_3 = "This is Sentence number 3.";  
  
_test_string_1.LowerFirstLetterOfEachWord();  
clsString::LowerFirstLetterOfEachWordByRef(_test_string_2);  
  
cout << _test_string_1.getValue() << "\n";  
cout << _test_string_2 << "\n";  
cout << clsString::LowerFirstLetterOfEachWord(_test_stirng_3) << "\n";  
```  
  
```output  
this is sentence number 1.  
this is sentence number 2.  
this is sentence number 3.  
```  
  
## Functionality #4  
`static void LowerStringByRef(string& source);`    
`static string LowerString(string source);`    
`void LowerString();`  
  
<u>Inputs :</u>    
`string& source` or `string source` : the string we want to manipulate, by reference or by value.  
   
<u>Outputs :</u>    
`string` : the by value function returns the new string, the by reference function edits the same string.  
  
<u>Explanation :</u>    
These functions convert all letters in a string to lower case letters.  
  
<u>Example of Usage :</u>  
```cpp  
clsString _test_string_1("This is SenteNce number 1.");  
string _test_string_2 = "This is SenteNce number 2.";  
string _test_stirng_3 = "This is SenteNce number 3.";  
  
_test_string_1.LowerString();  
clsString::LowerStringByRef(_test_string_2);  
  
cout << _test_string_1.getValue() << "\n";  
cout << _test_string_2 << "\n";  
cout << clsString::LowerString(_test_stirng_3) << "\n";  
```  
  
```output  
this is sentence number 1.  
this is sentence number 2.  
this is sentence number 3.  
```  
  
## Functionality #5  
`static void UpperStringByRef(string& source);`    
`static string UpperString(string source);`    
`void UpperString();`    
  
<u>Inputs :</u>    
`string& source` or `string source` : the string we want to manipulate, by reference or by value.  
   
<u>Outputs :</u>    
`string` : the by value function returns the new string, the by reference function edits the same string.  
  
<u>Explanation :</u>    
These functions convert all letters in a string to upper case letters.  
  
<u>Example of Usage :</u>  
```cpp  
clsString _test_string_1("This is SenteNce number 1.");  
string _test_string_2 = "This is SenteNce number 2.";  
string _test_stirng_3 = "This is SenteNce number 3.";  
  
_test_string_1.UpperString();  
clsString::UpperStringByRef(_test_string_2);  
  
cout << _test_string_1.getValue() << "\n";  
cout << _test_string_2 << "\n";  
cout << clsString::UpperString(_test_stirng_3) << "\n";  
```  
  
```output  
THIS IS SENTENCE NUMBER 1.  
THIS IS SENTENCE NUMBER 2.  
THIS IS SENTENCE NUMBER 3.  
```  
  
## Functionality #6  
`static void InvertCharByRef(char& c);`    
`static char InvertChar(char c);`  
  
<u>Inputs :</u>    
`char& c` or `char c` : the char we want to manipulate, by reference or by value.  
  
<u>Outputs :</u>    
`char` : the by value function returns the new string, the by reference function edits the same string.  
  
<u>Explanation :</u>    
These functions convert a char to its opposite case.    
If `a` to `A`.    
If `A` to `a`.  
  
<u>Example of Usage :</u>  
```cpp  
char _test_char_1 = 'a';  
char _test_char_2 = 'B';  
  
clsString::InvertCharByRef(_test_char_1);  
  
cout << _test_char_1 << "\n";  
cout << clsString::InvertChar(_test_char_2) << "\n";  
```  
  
```output  
A  
b  
```  
  
## Functionality #7  
`static void InvertStringCharsByRef(string& source);`    
`static string InvertStringChars(string source);`    
`void InvertStringChars();`  
  
<u>Inputs :</u>    
`string& source` or `string source` : the string we want to manipulate, by reference or by value.  
   
<u>Outputs :</u>    
`string` : the by value function returns the new string, the by reference function edits the same string.  
  
<u>Explanation :</u>    
These functions invert each letter in a string to its opposite case.    
`aB` to `Ab`.  
  
<u>Example of Usage :</u>  
```cpp  
clsString _test_string_1("This is SenteNce number 1.");  
string _test_string_2 = "This is SenteNce number 2.";  
string _test_stirng_3 = "This is SenteNce number 3.";  
  
_test_string_1.InvertStringChars();  
clsString::InvertStringCharsByRef(_test_string_2);  
  
cout << _test_string_1.getValue() << "\n";  
cout << _test_string_2 << "\n";  
cout << clsString::InvertStringChars(_test_stirng_3) << "\n";  
```  
  
```output  
tHIS IS sENTEnCE NUMBER 1.  
tHIS IS sENTEnCE NUMBER 2.  
tHIS IS sENTEnCE NUMBER 3.  
```  
  
## Functionality #8  
`static int CountCapitalLetters(string source);`    
`int CountCapitalLetters();`    
  
<u>Inputs :</u>    
`string source` : the string we want to work with.  
   
<u>Outputs :</u>    
`int` : the number of upper case letters.  
  
<u>Explanation :</u>    
These functions count the number of upper case letter in a string.  
  
<u>Example of Usage :</u>  
```cpp  
clsString _test_string_1("This is SenteNce number 1.");  
  
cout << _test_string_1.CountCapitalLetters() << "\n";  
cout << clsString::CountCapitalLetters("This is SenteNce number 2.") << "\n";  
```  
  
```output  
3  
3  
```  
  
## Functionality #9  
`static int CountLowerLetters(string source);`    
`int CountLowerLetters();`    
  
<u>Inputs :</u>    
`string source` : the string we want to work with.  
   
<u>Outputs :</u>    
`int` : the number of lower case letters.  
  
<u>Explanation :</u>    
These functions count the number of upper case letter in a string.  
  
<u>Example of Usage :</u>  
```cpp  
clsString _test_string_1("This is SenteNce number 1.");  
  
cout << _test_string_1.CountLowerLetters() << "\n";  
cout << clsString::CountLowerLetters("This is SenteNce number 2.") << "\n";  
```  
  
```output  
17  
17  
```  
  
## Functionality #10  
`static int CountLetters(string source, enLetterType letter_type = enLetterType::All);`    
`int CountLetters(enLetterType letter_type = enLetterType::All);`    
  
<u>Inputs :</u>    
`string source` : the string we want to work on.   
`enLetterType letter_type = enLetterType::All` : the kind of conversion the functions should do. It is `All` by default. Check the [Enum Section](#Enums).  
   
<u>Outputs :</u>    
`int` : the number of letters in the string of the specified kind.  
  
<u>Explanation :</u>    
These functions count the number of letters or `upper/lower` letters in the string.  
  
<u>Example of Usage :</u>  
```cpp  
clsString _test_string_1("This is SenteNce number 1.");  
  
cout << "Sentence 1 : " << _test_string_1.CountLetters(clsString::enLetterType::CapitalLetter) << "\n";  
cout << "Sentence 2 : " << clsString::CountLetters("This is SenteNce number 2.", clsString::enLetterType::LowerLetter) << "\n";  
  
cout << "Sentence 3 : " << clsString::CountLetters("This is SenteNce number 3.", clsString::enLetterType::All) << "\n";  
cout << "Sentence 4 : " << clsString::CountLetters("This is SenteNce number 4.") << "\n";  
```  
  
```output  
Sentence 1 : 3  
Sentence 2 : 17  
Sentence 3 : 26  
Sentence 4 : 26  
```  
  
## Functionality #11  
`static int CountLetterInString(string source, char c, bool match_case = true);`    
`int CountLetterInString(char c, bool match_case = true);`  
  
<u>Inputs :</u>    
`string source` : the string we want to work on.    
`char c` : the char we want to count.    
`bool match_case = true` : match case or don't match case.    
   
<u>Outputs :</u>    
`int` : the number of occurrence of that char.  
  
<u>Explanation :</u>    
These functions count the occurrence of a specific char in a string.  
  
<u>Example of Usage :</u>  
```cpp  
clsString _test_string_1("This is SenteNce number 1.");  
  
cout << _test_string_1.CountLetterInString('n', false) << "\n";  
cout << clsString::CountLetterInString(_test_string_1.getValue() , 'n', true) << "\n";  
```  
  
```output  
3  
2  
```  
  
## Functionality #12  
`static bool isVowel(char c);`  
  
<u>Inputs :</u>    
`char c` : the char we want to work on.  
   
<u>Outputs :</u>    
`bool` : vowel , or not vowel.  
  
<u>Explanation :</u>    
This function checks whether a char is vowel or not.   
  
<u>Example of Usage :</u>  
```cpp  
char _test_char_1 = 'e';  
char _test_char_2 = 'x';  
  
cout << clsString::isVowel(_test_char_1) << "\n";  
cout << clsString::isVowel(_test_char_2) << "\n";  
```  
  
```output  
1  
0  
```  
  
## Functionality #13  
`static int CountVowels(string source);`    
`int CountVowels();`  
  
<u>Inputs :</u>    
`strint source` : the string we want to work on.  
   
<u>Outputs :</u>    
`int` : number of vowel letters in the string.  
  
<u>Explanation :</u>    
These functions count the number of vowel letters in a string.  
  
<u>Example of Usage :</u>  
```cpp  
clsString _test_string_1("This is SenteNce number 1.");  
  
cout << _test_string_1.CountVowels() << "\n";  
cout << clsString::CountVowels(_test_string_1.getValue()) << "\n";  
```  
  
```output  
7  
7  
```  
  
## Functionality #14  
`static vector<char> GetVowels(string source);`    
`vector<char> GetVowels();`  
  
<u>Inputs :</u>    
`string source` : the string we want to work on.    
  
<u>Outputs :</u>    
`vector<char>` : the vowel letters found in the string.  
  
<u>Explanation :</u>    
These functions return the vowel letters in a string.  
  
<u>Example of Usage :</u>  
```cpp  
vector<char> _test_vector_1;  
vector<char> _test_vector_2;  
  
clsString _test_string_1("This is sentence nUmber 1.");  
  
_test_vector_1 = _test_string_1.GetVowels();  
_test_vector_2 = clsString::GetVowels(_test_string_1.getValue());  
  
PrintVector(_test_vector_1);  
PrintVector(_test_vector_2);  
```  
  
```output  
{i ,i ,e ,e ,e ,U ,e}  
{i ,i ,e ,e ,e ,U ,e}  
```  
  
<u>Functions used for the example :</u>  
```cpp  
void PrintVector(vector<char> _vec) {  
	cout << "{";  
	for (const char& c : _vec) {  
		cout << c << " ,";  
	}  
	cout << "\b\b} \n";  
}  
```  
  
## Functionality #15  
`static int CountWords(string source, string word_spliter);`    
`int CountWords(string word_spliter);`  
  
<u>Inputs :</u>    
`string source` : the string we want to work on.    
`string word_spliter` : for example    
- `word1 word2`, the splitter here is ` `, which is the space.    
- `word1#word2`, the splitter here is `#`.  
   
<u>Outputs :</u>    
`int` : the number of words in the string.  
  
<u>Explanation :</u>    
These functions return the number of words in a string depending on s specified splitter.  
  
<u>Example of Usage :</u>  
```cpp  
clsString _test_string_1("word1##word2##word3##word4");  
  
cout << _test_string_1.CountWords("##") << "\n";  
cout << clsString::CountWords("word1 word2 word3", " ") << "\n";  
```  
  
```output  
4  
3  
```  
  
## Functionality #16  
`static vector<string> Split(string source, string delimiter);`    
`vector<string> Split(string delimiter);`    
  
<u>Inputs :</u>    
`string source` : this is the string we want to manipulate.    
`string delimiter` : this is the separator that separates the words, it may be a space , `#` or anything.     
   
<u>Outputs :</u>    
`vector<string>` : the words.  
  
<u>Explanation :</u>    
These functions return the words in a string depending on a specified splitter.    
  
<u>Example of Usage :</u>    
```cpp  
vector<string> _test_vector_1;  
vector<string> _test_vector_2;  
  
clsString _test_string_1("####word1#word2#word3##");  
  
_test_vector_1 = _test_string_1.Split("#");  
_test_vector_2 = clsString::Split("word1    word2     ", " ");  
  
PrintVectorOfStrings(_test_vector_1);  
PrintVectorOfStrings(_test_vector_2);  
```  
  
```output  
{word1 ,word2 ,word3}  
{word1 ,word2}  
```  
  
<u>Functions used for the example :</u>  
```cpp  
void PrintVectorOfStrings(vector<string> _vec) {  
	cout << "{";  
	for (const string& s : _vec) {  
		cout << s << " ,";  
	}  
	cout << "\b\b} \n";  
}  
```  
  
## Functionality #17    
`static string TrimLeft(string source);`    
`void TrimLeft();`  
  
<u>Inputs :</u>    
`string source` : the string we want to work on.    
     
<u>Outputs :</u>    
`string` : the new edited string.    
    
<u>Explanation :</u>    
These functions trim the spaces on the left of a string.    
    
<u>Example of Usage :</u>    
```cpp    
clsString _test_string_1("        This is Sentence number 1.");    
string _test_stirng_2 = "         This is Sentence number 2.";    
    
cout << "Sentence 1 before : {" << _test_string_1.getValue() << "}\n";    
cout << "Sentence 2 before : {" << _test_stirng_2 << "}\n";    
    
_test_string_1.TrimLeft();    
    
cout << "\n";    
cout << "Sentence 1 after : {" << _test_string_1.getValue() << "}\n";    
cout << "Sentence 2 after : {" << clsString::TrimLeft(_test_stirng_2) << "}\n";    
```  
  
```output  
Sentence 1 before : {        This is Sentence number 1.}  
Sentence 2 before : {         This is Sentence number 2.}  
  
Sentence 1 after : {This is Sentence number 1.}  
Sentence 2 after : {This is Sentence number 2.}  
```  
  
## Functionality #18  
`static string TrimRight(string source);`  
`void TrimRight();`  
  
<u>Inputs :</u>  
`string source` : the string we want to work on.  
   
<u>Outputs :</u>  
`string` : the new edited string.  
  
<u>Explanation :</u>  
These functions trim the spaces on the right of a string.  
  
<u>Example of Usage :</u>  
```cpp  
clsString _test_string_1("This is Sentence number 1.  ");  
string _test_stirng_2 = "This is Sentence number 2.    ";  
  
cout << "Sentence 1 before : {" << _test_string_1.getValue() << "}\n";  
cout << "Sentence 2 before : {" << _test_stirng_2 << "}\n";  
  
_test_string_1.TrimRight();  
  
cout << "\n";  
cout << "Sentence 1 after : {" << _test_string_1.getValue() << "}\n";  
cout << "Sentence 2 after : {" << clsString::TrimRight(_test_stirng_2) << "}\n";  
```  
  
```output  
Sentence 1 before : {This is Sentence number 1.  }  
Sentence 2 before : {This is Sentence number 2.    }  
  
Sentence 1 after : {This is Sentence number 1.}  
Sentence 2 after : {This is Sentence number 2.}  
```  
  
## Functionality #19  
`static string Trim(string source);`  
`void Trim();`  
  
<u>Inputs :</u>  
`string source` : the string we want to work on.  
   
<u>Outputs :</u>  
`string` : the new edited string.  
  
<u>Explanation :</u>  
These functions trim the spaces on the left and on the right of a string.  
  
<u>Example of Usage :</u>  
```cpp  
clsString _test_string_1("    This is Sentence number 1.  ");  
string _test_stirng_2 = "     This is Sentence number 2.    ";  
  
cout << "Sentence 1 before : {" << _test_string_1.getValue() << "}\n";  
cout << "Sentence 2 before : {" << _test_stirng_2 << "}\n";  
  
_test_string_1.Trim();  
  
cout << "\n";  
cout << "Sentence 1 after : {" << _test_string_1.getValue() << "}\n";  
cout << "Sentence 2 after : {" << clsString::Trim(_test_stirng_2) << "}\n";  
```  
  
```output  
Sentence 1 before : {    This is Sentence number 1.  }  
Sentence 2 before : {     This is Sentence number 2.    }  
  
Sentence 1 after : {This is Sentence number 1.}  
Sentence 2 after : {This is Sentence number 2.}  
```  
  
## Functionality #20  
`static string JoinString(vector<string> strings, string separator);`  
`static string JoinString(string* strings, int size, string separator);`  
  
<u>Inputs :</u>  
`vector<string> strings` or `string* strings` : the words/strings we want to join together.  
`int size` : the size of the array.  
`string separator` : this is the separator that should separate the words, it may be a space , `#` or anything.   
   
<u>Outputs :</u>  
`string` : the joined string.  
  
<u>Explanation :</u>  
These functions take a separated words and join them with a specified separator.  
  
<u>Example of Usage :</u>  
```cpp  
vector<string> _test_vector_1 = { "word1", "word2", "word3" };  
string _test_array_1[] = {"word1", "word2", "word3", "word4"};  
  
cout << clsString::JoinString(_test_vector_1, " ") << "\n";  
cout << clsString::JoinString(_test_array_1, 4,  "#|#") << "\n";  
```  
  
```output  
word1 word2 word3  
word1#|#word2#|#word3#|#word4  
```  
  
## Functionality #21  
`static string ReversStringWords(string source, string separator);`  
`void ReversStringWords(string separator);`  
  
<u>Inputs :</u>  
`string source` : the string we want to word with.  
`string separator` : this is the separator that separates the words, it may be a space , `#` or anything.   
  
<u>Outputs :</u>  
`string` : the reversed string.  
  
<u>Explanation :</u>  
These functions reverse the words of a string.  
For example "this is a sentence" => "sentence a is this".  
  
<u>Example of Usage :</u>  
```cpp  
clsString _test_string_1("This is Sentence number 1.");  
string _test_stirng_2 = "This/is/Sentence/number/2./";  
  
cout << "Sentence 1 before : {" << _test_string_1.getValue() << "}\n";  
cout << "Sentence 2 before : {" << _test_stirng_2 << "}\n";  
  
_test_string_1.ReversStringWords(" ");  
  
cout << "\n";  
cout << "Sentence 1 after : {" << _test_string_1.getValue() << "}\n";  
cout << "Sentence 2 after : {" << clsString::ReversStringWords(_test_stirng_2, "/") << "}\n";  
```  
  
```output  
Sentence 1 before : {This is Sentence number 1.}  
Sentence 2 before : {This/is/Sentence/number/2./}  
  
Sentence 1 after : {1. number Sentence is This}  
Sentence 2 after : {2./number/Sentence/is/This}  
```  
  
## Functionality #22  
`static string ReplaceWordInString(string source, string old_word, string new_word);`  
`void ReplaceWordInString(string old_word, string new_word);`  
  
<u>Inputs :</u>  
`string source` : the string we want to work on.  
`string old_word` : the word we want to replace.  
`string new_word` : the new word we want to put.  
   
<u>Outputs :</u>  
`string` : the new edited string.  
  
<u>Explanation :</u>  
These functions replaces a specific word in a string with a specific new word.  
  
<u>Example of Usage :</u>  
```cpp  
clsString _test_string_1("this is the oldWord that we want to replace.");  
string _test_stirng_2 = "replace this with that";  
  
_test_string_1.ReplaceWordInString("oldWord", "newWord");  
  
cout << "{" << _test_string_1.getValue() << "}\n";  
cout << "{" << clsString::ReplaceWordInString(_test_stirng_2, "this", "that") << "}\n";  
```  
  
```output  
{this is the newWord that we want to replace.}  
{replace that with that}  
```  
  
## Functionality #23  
`static string RemovePunctuations(string source);`  
`void RemovePunctuations();`  
  
<u>Inputs :</u>  
`string source` : this is the string we want to manipulate.  
   
<u>Outputs :</u>  
`string` : the new manipulated string.  
  
<u>Explanation :</u>  
These functions remove any punctuation char from the string.  
  
<u>Example of Usage :</u>  
```cpp  
clsString _test_string_1("These are punctuations : [`!?:;.,{}], and there are more");  
string _test_stirng_2 = "These are punctuations : [`!?:;.,{}], and there are more";  
  
_test_string_1.RemovePunctuations();  
  
cout << "{" << _test_string_1.getValue() << "}\n";  
cout << "{" << clsString::RemovePunctuations(_test_stirng_2) << "}\n";  
```  
  
```output      
{These are punctuations   and there are more}    
{These are punctuations   and there are more}    
```    
