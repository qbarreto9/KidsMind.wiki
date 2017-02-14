cadastro

<%@ Page Language="C#" AutoEventWireup="true" CodeBehind="Cadastro.aspx.cs" Inherits="KidsMind.Cadastro" %>

<!DOCTYPE html>

<html xmlns="http://www.w3.org/1999/xhtml">
<head runat="server">
    <title></title>
    <link rel="stylesheet" type="text/css" href="estilo.css"/>
    <meta http-equiv="Content-Type" content="text/html; charset=utf-8"/>
</head>
<body>
    <form id="form1" runat="server">

      <div id="imagens"></div>

             <img src="nome.png" id="nome"/>
             <img src="Feed%20de%20postagem.png" id="feedp"/>
             <img src="Feed%20de%20noticia.png" id="feedn"/>
             <img src="Configuração.png" id="conf"/>
             <img src="Login.png" id="login"/>
             <img src="logout.png" id="logout"/>
        

       
        <div id="dive"> 

            <div id="englobando">

        <asp:Label ID="lblemail" runat="server" Text="Email"></asp:Label>
        <asp:TextBox ID="txtemail" runat="server"></asp:TextBox>
        <br />

        
        <asp:Label ID="lblnome_usuario" runat="server" Text="Nome de Usuario"></asp:Label>
        <asp:TextBox ID="txtnome_usuario" runat="server" ></asp:TextBox>
        <br />

        
        <asp:Label ID="lblsenha" runat="server" Text="Senha"></asp:Label>
        <asp:TextBox ID="txtsenha" runat="server"></asp:TextBox>
        <br />

        <asp:Label ID="lblidade" runat="server" Text="Idade"></asp:Label>
        <asp:TextBox ID="txtidade" runat="server"></asp:TextBox>
        </br>

        <asp:Button ID="Button1" runat="server" Text="Entrar" />
                </div>

            </div>
   
      

    </form>

     
       
</body>

</html>


_______________________________________________________________________________

estilo

body{

    background:white;

}
#imagens{

    position:absolute;    
    background:#A9A9A9;
    width:1300px;
    height:90px;
    right:0%;
    top:0%;
    
}

#dive{
    background-color:white;
    position:absolute;
    width:127px;
    height:198px;
    right:45%;
    top:40%;
    opacity:0.8;
  
}


#feedp{

    position:absolute;
    width:35px;
    height:35px;
    left:75%;
    top:3%;

}


#feedn{
    
    position:absolute;
    width:35px;
    height:35px;
    left:80%;
    top:3%;
}


#conf{

    position:absolute;
    width:35px;
    height:35px;
    left:85%;
    top:3%;

}


#login{

    position:absolute;
    width:35px;
    height:35px;
    left:90%;
    top:3%;

}

#logout{

    position:absolute;
    width:35px;
    height:35px;
    left:95%;
    top:3%;

}

#nome{

    position:absolute;
    width:180px;
    height:70px;
    right:84%;
    top:1%;
}


#englobando {

   
    position:absolute;
    width:127px;
    height:198px;
    right:60%;
    left:5%;
    top:0%;
   

}

________________________________________________________________________________

aspx

using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;
using System.Web.UI;
using System.Web.UI.WebControls;
using KidsMind.Entidades;

namespace KidsMind
{
    public partial class Cadastro : System.Web.UI.Page
    {
        protected void Page_Load(object sender, EventArgs e)
        {

        }

        protected void btnSalvar_Click(object sender, EventArgs e)
        {
            Usuario usuario = new Usuario();
            usuario.Email = txtemail.Text;
            usuario.Nome_usuario = txtnome_usuario.Text;
            usuario.Senha = Int16.Parse(txtsenha.Text); 
            usuario.Idade = Int16.Parse(txtidade.Text);
         
        }
    }
}

____________________________________________________________________________________________________________
Usuario

using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;

namespace KidsMind.Entidades
{
    public class Usuario
    {


        #region Atributos
        private String email;
        private String nome_usuario;
        private Int16 senha;
        private Int16 idade;
        #endregion


        #region Propriedade Get/Set
        public String Email
        {
            get { return email; }
            set { email = value; }
        }


        public String Nome_usuario
        {
            get { return nome_usuario; }
            set { nome_usuario = value; }
        }


        public Int16 Senha
        {
            get { return senha; }
            set { senha = value; }
        }


        public Int16 Idade
        {
            get { return idade; }
            set { idade = value; }
        }
        #endregion
    }
}
