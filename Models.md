In general, models in C# was used to encapsulate data into JSON string format or convert capsulated data from JSON string back into their original format.

**ECDH_ECDSA_Models**
```
class ECDH_ECDSA_Models
{
    public String ECDSA_PK_Base64String { get; set; }
    public String ECDH_SPK_Base64String { get; set; }
    public String ID_Checker_Message { get; set; }
}
```

**RegisterModel**
```
class RegisterModel
{
    public String UserIDCount { get; set; }
    public String UserIDChecker { get; set; }
    public String Error { get; set; }
}
```

**LoginModels**
```
public class LoginModels
{
    public String RequestStatus { get; set; }

    public String SignedRandomChallengeBase64String { get; set; }

    public String ServerECDSAPKBase64String { get; set; }
}
```

**CheckOutPageHolderModel**
```
public class CheckOutPageHolderModel
{
    public String PayPalOrderID { get; set; }

    public String CheckOutPageUrl { get; set; }

    public String InvoiceID { get; set; }
}
```

**FileCreationModel**
```
public class FileCreationModel
{
    public String Status { get; set; }

    public String FolderID { get; set; }
}
```