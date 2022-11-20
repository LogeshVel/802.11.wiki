Extensible Authentication Protocol 

[PPP](https://docs.oracle.com/cd/E19253-01/816-4555/pppsvrconfig.intro-7)

# EAP Packet Format

EAP is carried in PPP frames with a protocol number of 0xC227. There is no strict requirement that EAP run on PPP.

## Code

The Code field, the first field in the packet, is one byte long and identifies the type of EAP packet. It is used to interpret the Data field of the packet. 

## Identifier

The Identifier field is one byte long. It contains an unsigned integer used to match requests with responses to them. Retransmissions reuse the same identifier numbers, but new transmissions use new identifier numbers.


## Length

The Length field is two bytes long. It is the number of bytes in the entire packet, which includes the Code, Identifier, Length, and Data fields. On some link layer protocols, padding may be required. EAP assumes that any data in excess of the Length field is link-layer padding and can be ignored. 

## Data

The last field is the variable-length Data field. Depending on the type of packet, the Data field may be zero bytes long. Interpretation of the Data field is based on the value of the Code field.

![image](https://user-images.githubusercontent.com/69865283/202903273-f10940b8-e9ee-440e-a20b-54baf6bbeee6.png)

# EAP Requests and Responses

EAP exchanges are composed of requests and responses. The authenticator sends requests to the system seeking access, and based on the responses, access may be granted or denied.

![image](https://user-images.githubusercontent.com/69865283/202903422-1f748fd3-74f7-4086-8f43-575d0dee93f8.png)

- The Code field is set to 1 for requests and 2 for responses.

- The Identifier and Length fields are used as described in the previous section on the generic format. 

- The Data field carries the data used in requests and responses. 

- Each Data field carries one type of data, broken down into a type identifier code and the associated data

## Type

The Type field is a one-byte field that indicates the type of request or response. Only one type is used in each packet. With one exception, the Type field of the response matches the corresponding request. That exception is that when a request is unacceptable, the peer may send a NAK to suggest an alternative type. Types greater than or equal to 4 indicate authentication methods. 

## Type-Data 

The Type-Data field is a variable field that must be interpreted according to the rules for each type.

### Type code 1: Identity

![image](https://user-images.githubusercontent.com/69865283/202903601-8d8d4c09-f565-434c-9f8e-2620057f7603.png)

### Type Code 2: Notification

![image](https://user-images.githubusercontent.com/69865283/202903620-8cb20f56-c76d-407d-adec-e95a5e5e8315.png)

### Type code 3: NAK

![image](https://user-images.githubusercontent.com/69865283/202903642-d778a5be-a6b6-4b74-9bfe-eb384ed5134d.png)

### Type code 4: MD-5 Challenge

![image](https://user-images.githubusercontent.com/69865283/202903661-5e2545dc-414f-4bf1-a808-df413a4f3048.png)

### Type code 5: One-time password (OTP) 

![image](https://user-images.githubusercontent.com/69865283/202903680-5daacce0-5edd-47ae-90ef-0b8d4d80d9ef.png)

### Type code 6: Generic Token Card

![image](https://user-images.githubusercontent.com/69865283/202903699-86689897-9730-49dd-9f57-0ed028787c73.png)

### Type code 13: TLS

![image](https://user-images.githubusercontent.com/69865283/202903717-5dd77403-5c78-4cfb-8e78-ef783523e64a.png)

# EAP Success and Failure

![image](https://user-images.githubusercontent.com/69865283/202903880-9e2217a9-ca7c-4152-b860-be2761f876fe.png)

## Sample EAP Exchange 

![image](https://user-images.githubusercontent.com/69865283/202903927-4634a109-c33b-495b-9aa8-b3fd43b8c7ed.png)

![image](https://user-images.githubusercontent.com/69865283/202903948-467a055c-a63e-4fe5-85d2-8da14d69fafc.png)








