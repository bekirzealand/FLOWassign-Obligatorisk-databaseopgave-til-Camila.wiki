










**Implementer din database ved at udarbejde et script**

Bemærk, at dette script skal afleveres. Husk at tænke på implementering af constraints og forretningslogik.
Når vi skal udarbejde DB-scripts, er der en “best practice”, man følger, og det er for at sikre, at scriptet kan køre, og for overskuelighedens skyld: 
o	Opret eller vælg database
o	Opret tabeller
o	Definer primære nøgler
o	Opret fremmednøgler og relationer
o	Definer andre constraints (UNIQUE, CHECK, NOT NULL)
o	Opret triggers
o	Indsæt startdata (hvis nødvendigt)
o	Opret brugere og tildel rettigheder

•  Bemærk, at dette script skal afleveres. Husk at tænke på implementering af constraints og forretningslogik.
Når vi skal udarbejde DB-scripts, er der en “best practice”, man følger, og det er for at sikre, at scriptet kan køre, og for overskuelighedens skyld: 
o	Opret eller vælg database
o	Opret tabeller
o	Definer primære nøgler
o	Opret fremmednøgler og relationer
o	Definer andre constraints (UNIQUE, CHECK, NOT NULL)
o	Opret triggers
o	Indsæt startdata (hvis nødvendigt)
o	Opret brugere og tildel rettigheder




CREATE DATABASE JumpForFun;

CREATE TABLE "Member" (
Member_ID INT PRIMARY KEY,
Mobile_Number VARCHAR UNIQUE NOT NULL,
Email VARCHAR UNIQUE NOT NULL,
City VARCHAR NOT NULL,
First_Name VARCHAR NOT NULL,
Last_Name VARCHAR NOT null,
Birthdate char NOT NULL,
Creation_Date DATE,
Adress VARCHAR NOT NULL,
Postal_Code VARCHAR NOT NULL,
FOREIGN KEY (SubscriptionID) REFERENCES Subscriptions(SubscriptionID),
FOREIGN KEY (Preffered_Center) REFERENCES Center(Center_ID));

CREATE TABLE Trainer (
Trainer_ID INT PRIMARY KEY,
Name_Information VARCHAR NOT NULL,
FOREIGN KEY (FitnessCenterID) REFERENCES FitnessCenters(FitnessCenterID));

CREATE TABLE Subscription (
Subscription_ID INT PRIMARY KEY,
Subscription_Type VARCHAR NOT NULL,
FOREIGN KEY (SubscriptionID) REFERENCES Subscriptions(SubscriptionID));

CREATE TABLE Training_Room (
Room_ID INT PRIMARY KEY,
Center_Name VARCHAR NOT NULL,
Center_ID INT,
FOREIGN KEY (Center_ID) REFERENCES Center(Center_ID));

CREATE TABLE Class (
Class_ID INT PRIMARY KEY,
Class_Type VARCHAR NOT NULL,
Trainer_ID INT,
Training_Room_ID INT,
Start_Time TIME NOT NULL,
End_Time TIME NOT NULL,
Center_ID INT,
FOREIGN KEY (Trainer_ID) REFERENCES Trainer(Trainer_ID),
CHECK (Start_Time < End_Time));

CREATE TABLE Booking (
Booking_ID INT PRIMARY KEY,
Booking_Date DATE NOT NULL,
Member_ID INT NOT NULL,
Class_ID INT NOT NULL,
FOREIGN KEY (Member_ID) REFERENCES "Member"(Member_ID),
FOREIGN KEY (Class_ID) REFERENCES Class(Class_ID));

CREATE TRIGGER trg_CheckAgeBeforeInsert
ON "MEMBER"
INSTEAD OF INSERT
AS
    DECLARE @login_name VARCHAR
 
    SELECT  @login_name = login_name
    FROM    fitness center
    WHERE   session_id 
 
    IF EXISTS ( SELECT 0 FROM Deleted )
        BEGIN
            IF EXISTS ( SELECT 0 FROM Inserted ) 
                BEGIN
                    INSERT  INTO dbo.MemberAudit 
                            ( MemberID ,
                              Membernumber , 
                              MemberAddress ,
                            )
                            SELECT  D.MemberID ,
                                    D.MemberName ,
                                    D.MemberAddress ,
                                    @login_name ,
                                    GETDATE() ,
                                    'U'
                            FROM    Deleted D
                END
            ELSE
                BEGIN
                    INSERT  INTO dbo.MembersAudit
                            ( D.MemberID ,
                                    D.MemberName ,
                                    D.MemberAddress ,
                                    @login_name ,
                                    GETDATE() ,
                            )
                            SELECT  D.MemberID ,
                                    D.MemberName ,
                                    D.MemberAddress ,
                                    @login_name ,
                                    GETDATE() 
                                    'D'
                            FROM    Deleted D
                END  
        END
    ELSE
        BEGIN
            INSERT  INTO dbo.MemberAudit
                    ( D.MemberID ,
                                    D.MemberName ,
                                    D.MemberAddress ,
                                    @login_name ,
                    )
                    SELECT  D.MemberID ,
                                    D.MemberName ,
                                    D.MemberAddress ,
                                    @login_name ,
                                    GETDATE()  ,
                            'I'
                    FROM    Inserted I
        END
GO

INSERT INTO Center (Center_Name, City)
VALUES ('Holbækvej 7', 'Roskilde');

INSERT INTO "Member" (Mobile_Number, Email, First_Name, Last_Name, Birthdate, Adress, City, Postal_Code, Creation_Date, Preffered_Center, Subscription_ID),
VALUES ('53357244', 'ebu_aktas@hotmail.com', 'Ebu Bekir', 'Aktas', '2003-20-10', 'Marengovej 11', 'København S', '2300', GETDATE(), 1, 1);
