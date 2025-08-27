# Gotchas

## Tags: SecureString, Passwords, Assign, Variables, Visual Basic

lil knowledge share, for passwords, uipath will always return an input type as string for an Input Dialogue activity even if the IsPassword box is checked, it cannot be directly assigned as type SecureString so you have to convert the string outut from the input dialogue to SecureString using an assign activity and the expression in the pic
[EXAMPLE](gotchas.md)
