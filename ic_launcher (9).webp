package com.example.ass3

import android.os.Bundle
import android.widget.Button
import android.widget.EditText
import android.widget.TextView
import androidx.activity.enableEdgeToEdge
import androidx.appcompat.app.AppCompatActivity

class MainActivity : AppCompatActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        enableEdgeToEdge()
        setContentView(R.layout.activity_main)

        val weight=findViewById<EditText>(R.id.weight)
        val height=findViewById<EditText>(R.id.height)
        val calculate=findViewById<Button>(R.id.calculate)
        val result=findViewById<TextView>(R.id.result)

        calculate.setOnClickListener {
            val weights=weight.text.toString()
            val heights=height.text.toString()

            if(weights.isNotEmpty() && heights.isNotEmpty()){
                val weight=weights.toFloat()
                val height=heights.toFloat()/100
                val bmi=weight/(height*height)
                val results=when{
                    bmi<18.5->"Underweight"
                    bmi in 18.5..24.9->"Healthy"
                    bmi in 25.0..29.9->"Overweight"
                    else->"Obese"
                }
                result.text=String.format("BMI: %.2f\nCategory: %s",bmi,results)
            }else{
                result.text="Enter valid numbers!"
            }
        }
    }
}