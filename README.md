Algorithm Sum_Distinct
Input: Array A of size n, Array B of size m
Output: sum of distinct elements

Begin
    sum ← 0

    // Check elements of A
    For i ← 0 to n-1 do
        found ← false
        
        For j ← 0 to m-1 do
            If A[i] = B[j] then
                found ← true
            EndIf
        EndFor
        
        If found = false then
            sum ← sum + A[i]
        EndIf
    EndFor

    // Check elements of B
    For i ← 0 to m-1 do
        found ← false
        
        For j ← 0 to n-1 do
            If B[i] = A[j] then
                found ← true
            EndIf
        EndFor
        
        If found = false then
            sum ← sum + B[i]
        EndIf
    EndFor

    Print sum
End


Procedure dot_product(v1, v2, n, ps)
Begin
    ps ← 0
    
    For i ← 0 to n-1 do
        ps ← ps + (v1[i] * v2[i])
    EndFor
End

Algorithm Check_Orthogonal
Input: number_of_pairs

Begin
    For k ← 1 to number_of_pairs do
        
        Read n   // size of vectors
        
        Declare array v1[n]
        Declare array v2[n]
        
        // Input vectors
        For i ← 0 to n-1 do
            Read v1[i]
        EndFor
        
        For i ← 0 to n-1 do
            Read v2[i]
        EndFor
        
        Call dot_product(v1, v2, n, ps)
        
        If ps = 0 then
            Print "Vectors are orthogonal"
        Else
            Print "Vectors are NOT orthogonal"
        EndIf
        
    EndFor
End

Function dot_product(v1, v2, n)
Begin
    ps ← 0
    
    For i ← 0 to n-1 do
        ps ← ps + (v1[i] * v2[i])
    EndFor
    
    Return ps
End

Algorithm Check_Orthogonal_Function
Input: number_of_pairs

Begin
    For k ← 1 to number_of_pairs do
        
        Read n
        
        Declare array v1[n]
        Declare array v2[n]
        
        For i ← 0 to n-1 do
            Read v1[i]
        EndFor
        
        For i ← 0 to n-1 do
            Read v2[i]
        EndFor
        
        ps ← dot_product(v1, v2, n)
        
        If ps = 0 then
            Print "Vectors are orthogonal"
        Else
            Print "Vectors are NOT orthogonal"
        EndIf
        
    EndFor
End
