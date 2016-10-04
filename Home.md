# Generics
## Generics คืออะไร?
* Generic ช่วยให้ลดภาระในการเขียนโปรแกรม ในลักษณะที่มีอัลกอริทึมเดียวกันแต่ใช้ data type ต่างกัน
 * ตัวอย่าง Stack
<p align = "center">
<img src="https://github.com/OOP-2559/WEEK-09/blob/master/imgs/Picture1.png" width="300">
</p>

## ชนิดข้อมูลต่างกัน แต่ Algorithm เดียวกัน???
<p align = "center">
<img src="https://github.com/OOP-2559/WEEK-09/blob/master/imgs/Picture2.png" width="600">
</p>

```cs
class MyIntStack // Stack for ints
{
    int StackPointer = 0;
    int[] StackArray; // Array of int
 //   ↑                 int
//   int                ↓
    public void Push( int x ) // Input type: int
    {
        ...
    }   // int
        //  ↓
    public int Pop() // Return type: int
   {
       ...
   }
       ...
}
```