```
#$language = "VBScript"
#$interface = "1.0"

' script for logging in to multiple servers

Sub Main()
    ' turn on synchronous mode
    crt.Screen.Synchronous = True

    ' login name
    crt.Screen.WaitForString "sername:"
    crt.Screen.Send "root" & VbCr

    ' password
    crt.Screen.WaitForString "assword:"
    crt.Screen.Send "password123" & VbCr

    crt.Screen.Synchronous = False
End Sub
```