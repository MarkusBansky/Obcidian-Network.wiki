### How to start Guide. Creating your first neural network.

To start with, we need to initialize our network:
```csharp
NeuralNetwork myNetwork = new NeuralNetwork (3, 2, 1);
```
This creates a simple network with:
+ **3** inputs
+ **2** biases
+ **2** computational neurons
+ **1** output neuron

So here we are done with creation of our network. Now we need to set the input values that we will use for computation.

To set network's values write the folowing:
```csharp
float[] initialValues = { 0, 1, 0 };
myNetwork.SetInputValues (initialValues);
```

Now we have our network created, input values set, and we can calculate our first output:
```csharp
myNetwork.CalculateOutputs();
```

This line calculates the output for neural network input values and sets it to output neurons. In order to receive these values you need to get them using a specific function:
```csharp
float[] outputValues = myNetwork.GetOutputValues();
```

Now we have our values, but they can be bigger on smaller than those what we need. So to train our network you should use:
```csharp
float[] expectedValues = { 1 };
myNetwork.AdjustWeights (expectedValues);
```

This function trains network *1* time to adjust it's weights for better result.

#### Conclusion
```csharp
class Program
{
    static void Main (string[] args)
    {
        float[] expectedValues, initialValues, outputValues;

        // Create a network
        NeuralNetwork myNetwork = new NeuralNetwork (3, 2, 1);
        
        // Set input values
        initialValues = { 0, 1, 0 };
        myNetwork.SetInputValues (initialValues);

        // Calculate outputs
        myNetwork.CalculateOutputs();

        // Display outputs
        outputValues = myNetwork.GetOutputValues();
        Console.WriteLine(string.Join (", ", outputValues));

        // Train network
        expectedValues = { 1 };
        myNetwork.AdjustWeights (expectedValues);

        // Display new outputs once more
        outputValues = myNetwork.GetOutputValues();
        Console.WriteLine(string.Join (", ", outputValues));
    }
}
```

### Export JSON

Neural networks LITE library has a method to export it's neurons, connections and their states as JSON string.

To do so, enter the following command:
```csharp
myNetwork.ExportJson ();
```

###### Example Result

```json
{
  "neurons": [
    {
      "input": 0,
      "output": 0,
      "id": "20AB404C7A9D03E8DFD26697524CE97B"
    },
    {
      "input": 0,
      "output": 1,
      "id": "549A004FEFAF9140B4BBE789ADDEE267"
    },
    {
      "input": 0,
      "output": 0,
      "id": "20AB404C7A9D03E8DFD26697524CE97B"
    },
    {
      "input": 0,
      "output": 1,
      "id": "549A004FEFAF9140B4BBE789ADDEE267"
    },
    {
      "input": 0,
      "output": 1,
      "id": "549A004FEFAF9140B4BBE789ADDEE267"
    },
    {
      "input": 1.099396,
      "output": 0.7501469,
      "id": "B670A0C8460159C4FDEC50CCC1351F45"
    },
    {
      "input": 1.338806,
      "output": 0.7922935,
      "id": "98F9D1BBBC875429C57A2F5AFD3E4A9A"
    },
    {
      "input": 0.5171862,
      "output": 0.6264896,
      "id": "CBC2962BCB7C26BC80E565BC54B9925F"
    }
  ],
  "connections": [
    {
      "from": 0,
      "to": 5,
      "weight": 0.8801973
    },
    {
      "from": 0,
      "to": 6,
      "weight": 0.9313396
    },
    {
      "from": 1,
      "to": 5,
      "weight": 0.36939
    },
    {
      "from": 1,
      "to": 6,
      "weight": 0.8022977
    },
    {
      "from": 2,
      "to": 5,
      "weight": 0.7281479
    },
    {
      "from": 2,
      "to": 6,
      "weight": 0.6068013
    },
    {
      "from": 3,
      "to": 5,
      "weight": 0.7300058
    },
    {
      "from": 4,
      "to": 6,
      "weight": 0.5365085
    },
    {
      "from": 5,
      "to": 7,
      "weight": 0.3711388
    },
    {
      "from": 6,
      "to": 7,
      "weight": 0.3013752
    }
  ]
}
```