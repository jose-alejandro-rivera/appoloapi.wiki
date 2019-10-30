Modelo Implementado 

´´´sql
USE [master]
GO
/****** Object:  Database [Apolo]    Script Date: 25/10/2019 5:01:58 p. m. ******/
CREATE DATABASE [Apolo]
 CONTAINMENT = NONE
 ON  PRIMARY 
( NAME = N'Apolo', FILENAME = N'C:\Program Files\Microsoft SQL Server\MSSQL14.MSSQLSERVER\MSSQL\DATA\Apolo.mdf' , SIZE = 8192KB , MAXSIZE = UNLIMITED, FILEGROWTH = 65536KB )
 LOG ON 
( NAME = N'Apolo_log', FILENAME = N'C:\Program Files\Microsoft SQL Server\MSSQL14.MSSQLSERVER\MSSQL\DATA\Apolo_log.ldf' , SIZE = 8192KB , MAXSIZE = 2048GB , FILEGROWTH = 65536KB )
GO
ALTER DATABASE [Apolo] SET COMPATIBILITY_LEVEL = 140
GO
IF (1 = FULLTEXTSERVICEPROPERTY('IsFullTextInstalled'))
begin
EXEC [Apolo].[dbo].[sp_fulltext_database] @action = 'enable'
end
GO
ALTER DATABASE [Apolo] SET ANSI_NULL_DEFAULT OFF 
GO
ALTER DATABASE [Apolo] SET ANSI_NULLS OFF 
GO
ALTER DATABASE [Apolo] SET ANSI_PADDING OFF 
GO
ALTER DATABASE [Apolo] SET ANSI_WARNINGS OFF 
GO
ALTER DATABASE [Apolo] SET ARITHABORT OFF 
GO
ALTER DATABASE [Apolo] SET AUTO_CLOSE OFF 
GO
ALTER DATABASE [Apolo] SET AUTO_SHRINK OFF 
GO
ALTER DATABASE [Apolo] SET AUTO_UPDATE_STATISTICS ON 
GO
ALTER DATABASE [Apolo] SET CURSOR_CLOSE_ON_COMMIT OFF 
GO
ALTER DATABASE [Apolo] SET CURSOR_DEFAULT  GLOBAL 
GO
ALTER DATABASE [Apolo] SET CONCAT_NULL_YIELDS_NULL OFF 
GO
ALTER DATABASE [Apolo] SET NUMERIC_ROUNDABORT OFF 
GO
ALTER DATABASE [Apolo] SET QUOTED_IDENTIFIER OFF 
GO
ALTER DATABASE [Apolo] SET RECURSIVE_TRIGGERS OFF 
GO
ALTER DATABASE [Apolo] SET  DISABLE_BROKER 
GO
ALTER DATABASE [Apolo] SET AUTO_UPDATE_STATISTICS_ASYNC OFF 
GO
ALTER DATABASE [Apolo] SET DATE_CORRELATION_OPTIMIZATION OFF 
GO
ALTER DATABASE [Apolo] SET TRUSTWORTHY OFF 
GO
ALTER DATABASE [Apolo] SET ALLOW_SNAPSHOT_ISOLATION OFF 
GO
ALTER DATABASE [Apolo] SET PARAMETERIZATION SIMPLE 
GO
ALTER DATABASE [Apolo] SET READ_COMMITTED_SNAPSHOT OFF 
GO
ALTER DATABASE [Apolo] SET HONOR_BROKER_PRIORITY OFF 
GO
ALTER DATABASE [Apolo] SET RECOVERY SIMPLE 
GO
ALTER DATABASE [Apolo] SET  MULTI_USER 
GO
ALTER DATABASE [Apolo] SET PAGE_VERIFY CHECKSUM  
GO
ALTER DATABASE [Apolo] SET DB_CHAINING OFF 
GO
ALTER DATABASE [Apolo] SET FILESTREAM( NON_TRANSACTED_ACCESS = OFF ) 
GO
ALTER DATABASE [Apolo] SET TARGET_RECOVERY_TIME = 60 SECONDS 
GO
ALTER DATABASE [Apolo] SET DELAYED_DURABILITY = DISABLED 
GO
ALTER DATABASE [Apolo] SET QUERY_STORE = OFF
GO
USE [Apolo]
GO
/****** Object:  Schema [admin]    Script Date: 25/10/2019 5:01:58 p. m. ******/
CREATE SCHEMA [admin]
GO
/****** Object:  Table [dbo].[Atencion]    Script Date: 25/10/2019 5:01:58 p. m. ******/
SET ANSI_NULLS ON
GO
SET QUOTED_IDENTIFIER ON
GO
CREATE TABLE [dbo].[Atencion](
	[Id_Atencion] [bigint] IDENTITY(1,1) NOT NULL,
	[CodLogin] [bigint] NOT NULL,
	[CodFlujo] [int] NOT NULL,
	[Fecha] [smalldatetime] NOT NULL,
PRIMARY KEY CLUSTERED 
(
	[Id_Atencion] ASC
)WITH (PAD_INDEX = OFF, STATISTICS_NORECOMPUTE = OFF, IGNORE_DUP_KEY = OFF, ALLOW_ROW_LOCKS = ON, ALLOW_PAGE_LOCKS = ON) ON [PRIMARY]
) ON [PRIMARY]
GO
/****** Object:  Table [dbo].[AtencionCampo]    Script Date: 25/10/2019 5:01:58 p. m. ******/
SET ANSI_NULLS ON
GO
SET QUOTED_IDENTIFIER ON
GO
CREATE TABLE [dbo].[AtencionCampo](
	[Id_AtencionCampo] [bigint] IDENTITY(1,1) NOT NULL,
	[CodAtencionPaso] [bigint] NOT NULL,
	[CodCampo] [int] NOT NULL,
	[ValorCampo] [varchar](8000) NULL,
	[Fecha] [smalldatetime] NOT NULL,
 CONSTRAINT [PK__Atencion__2E870D488EC78672] PRIMARY KEY CLUSTERED 
(
	[Id_AtencionCampo] ASC
)WITH (PAD_INDEX = OFF, STATISTICS_NORECOMPUTE = OFF, IGNORE_DUP_KEY = OFF, ALLOW_ROW_LOCKS = ON, ALLOW_PAGE_LOCKS = ON) ON [PRIMARY]
) ON [PRIMARY]
GO
/****** Object:  Table [dbo].[AtencionPaso]    Script Date: 25/10/2019 5:01:58 p. m. ******/
SET ANSI_NULLS ON
GO
SET QUOTED_IDENTIFIER ON
GO
CREATE TABLE [dbo].[AtencionPaso](
	[Id_AtencionPaso] [bigint] IDENTITY(1,1) NOT NULL,
	[CodAtencion] [bigint] NULL,
	[CodPaso] [int] NOT NULL,
	[Secuencia] [int] NOT NULL,
	[Soluciona] [bit] NOT NULL,
	[Fecha] [smalldatetime] NOT NULL,
 CONSTRAINT [PK__Atencion__226CC1F5B5C65C60] PRIMARY KEY CLUSTERED 
(
	[Id_AtencionPaso] ASC
)WITH (PAD_INDEX = OFF, STATISTICS_NORECOMPUTE = OFF, IGNORE_DUP_KEY = OFF, ALLOW_ROW_LOCKS = ON, ALLOW_PAGE_LOCKS = ON) ON [PRIMARY]
) ON [PRIMARY]
GO
/****** Object:  Table [dbo].[AtencionProceso]    Script Date: 25/10/2019 5:01:58 p. m. ******/
SET ANSI_NULLS ON
GO
SET QUOTED_IDENTIFIER ON
GO
CREATE TABLE [dbo].[AtencionProceso](
	[Id_AtencionProceso] [bigint] IDENTITY(1,1) NOT NULL,
	[CodAtencionPaso] [bigint] NOT NULL,
	[CodProceso] [int] NOT NULL,
	[TipoServicio] [varchar](50) NULL,
	[Servicio] [varchar](255) NOT NULL,
	[Request] [varchar](200) NULL,
	[Response] [varchar](200) NULL,
	[Fecha] [smalldatetime] NOT NULL,
PRIMARY KEY CLUSTERED 
(
	[Id_AtencionProceso] ASC
)WITH (PAD_INDEX = OFF, STATISTICS_NORECOMPUTE = OFF, IGNORE_DUP_KEY = OFF, ALLOW_ROW_LOCKS = ON, ALLOW_PAGE_LOCKS = ON) ON [PRIMARY]
) ON [PRIMARY]
GO
/****** Object:  Table [dbo].[AtencionProcesoSalida]    Script Date: 25/10/2019 5:01:58 p. m. ******/
SET ANSI_NULLS ON
GO
SET QUOTED_IDENTIFIER ON
GO
CREATE TABLE [dbo].[AtencionProcesoSalida](
	[Id_AtencionProcesoSalida] [bigint] IDENTITY(1,1) NOT NULL,
	[CodAtencionProceso] [bigint] NOT NULL,
	[CodProcesoSalida] [int] NOT NULL,
	[Valor] [varchar](4000) NULL,
	[Fecha] [smalldatetime] NOT NULL,
PRIMARY KEY CLUSTERED 
(
	[Id_AtencionProcesoSalida] ASC
)WITH (PAD_INDEX = OFF, STATISTICS_NORECOMPUTE = OFF, IGNORE_DUP_KEY = OFF, ALLOW_ROW_LOCKS = ON, ALLOW_PAGE_LOCKS = ON) ON [PRIMARY]
) ON [PRIMARY]
GO
/****** Object:  Table [dbo].[Campo]    Script Date: 25/10/2019 5:01:58 p. m. ******/
SET ANSI_NULLS ON
GO
SET QUOTED_IDENTIFIER ON
GO
CREATE TABLE [dbo].[Campo](
	[Id_Campo] [int] IDENTITY(1,1) NOT NULL,
	[NomCampo] [varchar](255) NOT NULL,
	[Descripcion] [varchar](400) NULL,
	[Tipo] [varchar](50) NOT NULL,
	[Longitud] [int] NOT NULL,
	[Fecha] [datetime] NOT NULL,
	[Usuario] [varchar](100) NOT NULL,
PRIMARY KEY CLUSTERED 
(
	[Id_Campo] ASC
)WITH (PAD_INDEX = OFF, STATISTICS_NORECOMPUTE = OFF, IGNORE_DUP_KEY = OFF, ALLOW_ROW_LOCKS = ON, ALLOW_PAGE_LOCKS = ON) ON [PRIMARY]
) ON [PRIMARY]
GO
/****** Object:  Table [dbo].[CampoLista]    Script Date: 25/10/2019 5:01:58 p. m. ******/
SET ANSI_NULLS ON
GO
SET QUOTED_IDENTIFIER ON
GO
CREATE TABLE [dbo].[CampoLista](
	[Id_CampoLista] [int] IDENTITY(1,1) NOT NULL,
	[CodCampo] [int] NOT NULL,
	[Llave] [varchar](100) NOT NULL,
	[Descripcion] [varchar](255) NOT NULL,
	[Fecha] [smalldatetime] NOT NULL,
	[Usuario] [varchar](100) NOT NULL,
PRIMARY KEY CLUSTERED 
(
	[Id_CampoLista] ASC
)WITH (PAD_INDEX = OFF, STATISTICS_NORECOMPUTE = OFF, IGNORE_DUP_KEY = OFF, ALLOW_ROW_LOCKS = ON, ALLOW_PAGE_LOCKS = ON) ON [PRIMARY]
) ON [PRIMARY]
GO
/****** Object:  Table [dbo].[CategoriaFlujo]    Script Date: 25/10/2019 5:01:58 p. m. ******/
SET ANSI_NULLS ON
GO
SET QUOTED_IDENTIFIER ON
GO
CREATE TABLE [dbo].[CategoriaFlujo](
	[Id_CategoriaFlujo] [int] IDENTITY(1,1) NOT NULL,
	[NomCategoriaFlujo] [varchar](100) NOT NULL,
	[Activo] [bit] NOT NULL,
	[Fecha] [smalldatetime] NOT NULL,
	[Usuario] [varchar](100) NOT NULL,
PRIMARY KEY CLUSTERED 
(
	[Id_CategoriaFlujo] ASC
)WITH (PAD_INDEX = OFF, STATISTICS_NORECOMPUTE = OFF, IGNORE_DUP_KEY = OFF, ALLOW_ROW_LOCKS = ON, ALLOW_PAGE_LOCKS = ON) ON [PRIMARY]
) ON [PRIMARY]
GO
/****** Object:  Table [dbo].[Cuestionario]    Script Date: 25/10/2019 5:01:58 p. m. ******/
SET ANSI_NULLS ON
GO
SET QUOTED_IDENTIFIER ON
GO
CREATE TABLE [dbo].[Cuestionario](
	[Id_Cuestionario] [int] IDENTITY(1,1) NOT NULL,
	[NomCuestionario] [varchar](255) NOT NULL,
	[Descripcion] [varchar](500) NULL,
	[Activo] [bit] NOT NULL,
	[Fecha] [smalldatetime] NOT NULL,
	[Usuario] [varchar](100) NOT NULL,
 CONSTRAINT [PK__Cuestion__DEC339FD249E83F5] PRIMARY KEY CLUSTERED 
(
	[Id_Cuestionario] ASC
)WITH (PAD_INDEX = OFF, STATISTICS_NORECOMPUTE = OFF, IGNORE_DUP_KEY = OFF, ALLOW_ROW_LOCKS = ON, ALLOW_PAGE_LOCKS = ON) ON [PRIMARY]
) ON [PRIMARY]
GO
/****** Object:  Table [dbo].[CuestionarioCampo]    Script Date: 25/10/2019 5:01:58 p. m. ******/
SET ANSI_NULLS ON
GO
SET QUOTED_IDENTIFIER ON
GO
CREATE TABLE [dbo].[CuestionarioCampo](
	[Id_CuestionarioCampo] [int] IDENTITY(1,1) NOT NULL,
	[CodCuestionario] [int] NOT NULL,
	[CodCampo] [int] NOT NULL,
	[Orden] [int] NOT NULL,
	[Obligatorio] [bit] NOT NULL,
	[Fecha] [smalldatetime] NOT NULL,
	[Usuario] [varchar](100) NOT NULL,
 CONSTRAINT [PK__Cuestion__76B3F62B8C82792C] PRIMARY KEY CLUSTERED 
(
	[Id_CuestionarioCampo] ASC
)WITH (PAD_INDEX = OFF, STATISTICS_NORECOMPUTE = OFF, IGNORE_DUP_KEY = OFF, ALLOW_ROW_LOCKS = ON, ALLOW_PAGE_LOCKS = ON) ON [PRIMARY]
) ON [PRIMARY]
GO
/****** Object:  Table [dbo].[Flujo]    Script Date: 25/10/2019 5:01:58 p. m. ******/
SET ANSI_NULLS ON
GO
SET QUOTED_IDENTIFIER ON
GO
CREATE TABLE [dbo].[Flujo](
	[Id_Flujo] [int] IDENTITY(1,1) NOT NULL,
	[NomFlujo] [varchar](255) NOT NULL,
	[CodCategoriaFlujo] [int] NOT NULL,
	[CodPaso_Inicial] [int] NOT NULL,
	[Descripcion] [varchar](4000) NOT NULL,
	[Orden] [int] NOT NULL,
	[Activo] [bit] NOT NULL,
	[Fecha] [smalldatetime] NOT NULL,
	[Usuario] [varchar](100) NOT NULL,
PRIMARY KEY CLUSTERED 
(
	[Id_Flujo] ASC
)WITH (PAD_INDEX = OFF, STATISTICS_NORECOMPUTE = OFF, IGNORE_DUP_KEY = OFF, ALLOW_ROW_LOCKS = ON, ALLOW_PAGE_LOCKS = ON) ON [PRIMARY]
) ON [PRIMARY]
GO
/****** Object:  Table [dbo].[FlujoPaso]    Script Date: 25/10/2019 5:01:58 p. m. ******/
SET ANSI_NULLS ON
GO
SET QUOTED_IDENTIFIER ON
GO
CREATE TABLE [dbo].[FlujoPaso](
	[Id_FlujoPaso] [int] NOT NULL,
	[CodFlujo] [int] NOT NULL,
	[CodPaso_Origen] [int] NOT NULL,
	[CodPaso_Destino] [int] NOT NULL,
	[Orden] [int] NOT NULL,
	[Activo] [bit] NOT NULL,
	[Finaliza] [bit] NOT NULL,
	[Fecha] [smalldatetime] NOT NULL,
	[Usuario] [varchar](100) NOT NULL,
 CONSTRAINT [PK_FlujoPaso] PRIMARY KEY CLUSTERED 
(
	[Id_FlujoPaso] ASC
)WITH (PAD_INDEX = OFF, STATISTICS_NORECOMPUTE = OFF, IGNORE_DUP_KEY = OFF, ALLOW_ROW_LOCKS = ON, ALLOW_PAGE_LOCKS = ON) ON [PRIMARY]
) ON [PRIMARY]
GO
/****** Object:  Table [dbo].[Login]    Script Date: 25/10/2019 5:01:58 p. m. ******/
SET ANSI_NULLS ON
GO
SET QUOTED_IDENTIFIER ON
GO
CREATE TABLE [dbo].[Login](
	[Id_Login] [bigint] IDENTITY(1,1) NOT NULL,
	[Usuario] [varchar](50) NOT NULL,
	[Fecha] [smalldatetime] NOT NULL,
PRIMARY KEY CLUSTERED 
(
	[Id_Login] ASC
)WITH (PAD_INDEX = OFF, STATISTICS_NORECOMPUTE = OFF, IGNORE_DUP_KEY = OFF, ALLOW_ROW_LOCKS = ON, ALLOW_PAGE_LOCKS = ON) ON [PRIMARY]
) ON [PRIMARY]
GO
/****** Object:  Table [dbo].[Paso]    Script Date: 25/10/2019 5:01:58 p. m. ******/
SET ANSI_NULLS ON
GO
SET QUOTED_IDENTIFIER ON
GO
CREATE TABLE [dbo].[Paso](
	[Id_Paso] [int] IDENTITY(1,1) NOT NULL,
	[NomPaso] [varchar](255) NOT NULL,
	[Descripcion] [varchar](4000) NOT NULL,
	[Activo] [bit] NOT NULL,
	[CodCuestionario] [int] NULL,
	[CodProceso] [int] NULL,
	[Fecha] [smalldatetime] NOT NULL,
	[Usuario] [varchar](100) NOT NULL,
PRIMARY KEY CLUSTERED 
(
	[Id_Paso] ASC
)WITH (PAD_INDEX = OFF, STATISTICS_NORECOMPUTE = OFF, IGNORE_DUP_KEY = OFF, ALLOW_ROW_LOCKS = ON, ALLOW_PAGE_LOCKS = ON) ON [PRIMARY]
) ON [PRIMARY]
GO
/****** Object:  Table [dbo].[Proceso]    Script Date: 25/10/2019 5:01:58 p. m. ******/
SET ANSI_NULLS ON
GO
SET QUOTED_IDENTIFIER ON
GO
CREATE TABLE [dbo].[Proceso](
	[Id_Proceso] [int] IDENTITY(1,1) NOT NULL,
	[NomProceso] [varchar](255) NOT NULL,
	[Descripcion] [varchar](500) NULL,
	[TipoServicio] [varchar](50) NOT NULL,
	[Servicio] [varchar](255) NULL,
	[Request] [varchar](4000) NULL,
	[Activo] [bit] NULL,
	[Fecha] [smalldatetime] NOT NULL,
	[Usuario] [varchar](100) NOT NULL,
 CONSTRAINT [PK__Proceso__7DD3D9EAF89B73B0] PRIMARY KEY CLUSTERED 
(
	[Id_Proceso] ASC
)WITH (PAD_INDEX = OFF, STATISTICS_NORECOMPUTE = OFF, IGNORE_DUP_KEY = OFF, ALLOW_ROW_LOCKS = ON, ALLOW_PAGE_LOCKS = ON) ON [PRIMARY]
) ON [PRIMARY]
GO
/****** Object:  Table [dbo].[ProcesoSalida]    Script Date: 25/10/2019 5:01:58 p. m. ******/
SET ANSI_NULLS ON
GO
SET QUOTED_IDENTIFIER ON
GO
CREATE TABLE [dbo].[ProcesoSalida](
	[Id_ProcesoSalida] [int] IDENTITY(1,1) NOT NULL,
	[NomProcesoSalida] [varchar](100) NOT NULL,
	[Sigla] [varchar](50) NOT NULL,
	[CodProceso] [int] NOT NULL,
	[Criterio_Busqueda] [varchar](500) NOT NULL,
	[Fecha] [smalldatetime] NOT NULL,
	[Usuario] [varchar](100) NOT NULL,
PRIMARY KEY CLUSTERED 
(
	[Id_ProcesoSalida] ASC
)WITH (PAD_INDEX = OFF, STATISTICS_NORECOMPUTE = OFF, IGNORE_DUP_KEY = OFF, ALLOW_ROW_LOCKS = ON, ALLOW_PAGE_LOCKS = ON) ON [PRIMARY]
) ON [PRIMARY]
GO
ALTER TABLE [dbo].[Atencion] ADD  DEFAULT (getdate()) FOR [Fecha]
GO
ALTER TABLE [dbo].[AtencionPaso] ADD  CONSTRAINT [DF__AtencionP__Soluc__1EA48E88]  DEFAULT ((0)) FOR [Soluciona]
GO
ALTER TABLE [dbo].[AtencionProceso] ADD  DEFAULT (getdate()) FOR [Fecha]
GO
ALTER TABLE [dbo].[AtencionProcesoSalida] ADD  DEFAULT (getdate()) FOR [Fecha]
GO
ALTER TABLE [dbo].[Campo] ADD  DEFAULT (getdate()) FOR [Fecha]
GO
ALTER TABLE [dbo].[Campo] ADD  DEFAULT (user_name()) FOR [Usuario]
GO
ALTER TABLE [dbo].[CampoLista] ADD  DEFAULT (getdate()) FOR [Fecha]
GO
ALTER TABLE [dbo].[CampoLista] ADD  DEFAULT (user_name()) FOR [Usuario]
GO
ALTER TABLE [dbo].[CategoriaFlujo] ADD  DEFAULT (getdate()) FOR [Fecha]
GO
ALTER TABLE [dbo].[CategoriaFlujo] ADD  DEFAULT (user_name()) FOR [Usuario]
GO
ALTER TABLE [dbo].[Cuestionario] ADD  CONSTRAINT [DF__Cuestiona__Fecha__76969D2E]  DEFAULT (getdate()) FOR [Fecha]
GO
ALTER TABLE [dbo].[Cuestionario] ADD  CONSTRAINT [DF__Cuestiona__Usuar__778AC167]  DEFAULT (user_name()) FOR [Usuario]
GO
ALTER TABLE [dbo].[CuestionarioCampo] ADD  CONSTRAINT [DF__Cuestiona__Fecha__7A672E12]  DEFAULT (getdate()) FOR [Fecha]
GO
ALTER TABLE [dbo].[CuestionarioCampo] ADD  CONSTRAINT [DF__Cuestiona__Usuar__7B5B524B]  DEFAULT (user_name()) FOR [Usuario]
GO
ALTER TABLE [dbo].[Flujo] ADD  DEFAULT (getdate()) FOR [Fecha]
GO
ALTER TABLE [dbo].[Flujo] ADD  DEFAULT (user_name()) FOR [Usuario]
GO
ALTER TABLE [dbo].[FlujoPaso] ADD  CONSTRAINT [DF__FlujoPaso__Fecha__04E4BC85]  DEFAULT (getdate()) FOR [Fecha]
GO
ALTER TABLE [dbo].[FlujoPaso] ADD  CONSTRAINT [DF__FlujoPaso__Usuar__05D8E0BE]  DEFAULT (user_name()) FOR [Usuario]
GO
ALTER TABLE [dbo].[Login] ADD  DEFAULT (getdate()) FOR [Fecha]
GO
ALTER TABLE [dbo].[Paso] ADD  DEFAULT (getdate()) FOR [Fecha]
GO
ALTER TABLE [dbo].[Paso] ADD  DEFAULT (user_name()) FOR [Usuario]
GO
ALTER TABLE [dbo].[Proceso] ADD  CONSTRAINT [DF__Proceso__Fecha__0C85DE4D]  DEFAULT (getdate()) FOR [Fecha]
GO
ALTER TABLE [dbo].[Proceso] ADD  CONSTRAINT [DF__Proceso__Usuario__0D7A0286]  DEFAULT (user_name()) FOR [Usuario]
GO
ALTER TABLE [dbo].[ProcesoSalida] ADD  DEFAULT (getdate()) FOR [Fecha]
GO
ALTER TABLE [dbo].[ProcesoSalida] ADD  DEFAULT (user_name()) FOR [Usuario]
GO
ALTER TABLE [dbo].[Atencion]  WITH CHECK ADD  CONSTRAINT [FK_Atencion_Flujo] FOREIGN KEY([CodFlujo])
REFERENCES [dbo].[Flujo] ([Id_Flujo])
GO
ALTER TABLE [dbo].[Atencion] CHECK CONSTRAINT [FK_Atencion_Flujo]
GO
ALTER TABLE [dbo].[Atencion]  WITH CHECK ADD  CONSTRAINT [FK_Atencion_Login] FOREIGN KEY([CodLogin])
REFERENCES [dbo].[Login] ([Id_Login])
GO
ALTER TABLE [dbo].[Atencion] CHECK CONSTRAINT [FK_Atencion_Login]
GO
ALTER TABLE [dbo].[AtencionCampo]  WITH CHECK ADD  CONSTRAINT [FK_AtencionCampo_AtencionPaso] FOREIGN KEY([CodAtencionPaso])
REFERENCES [dbo].[AtencionPaso] ([Id_AtencionPaso])
GO
ALTER TABLE [dbo].[AtencionCampo] CHECK CONSTRAINT [FK_AtencionCampo_AtencionPaso]
GO
ALTER TABLE [dbo].[AtencionPaso]  WITH CHECK ADD  CONSTRAINT [FK_AtencionPaso_Atencion] FOREIGN KEY([CodAtencion])
REFERENCES [dbo].[Atencion] ([Id_Atencion])
GO
ALTER TABLE [dbo].[AtencionPaso] CHECK CONSTRAINT [FK_AtencionPaso_Atencion]
GO
ALTER TABLE [dbo].[AtencionProceso]  WITH CHECK ADD  CONSTRAINT [FK_AtencionProceso_AtencionPaso] FOREIGN KEY([CodAtencionPaso])
REFERENCES [dbo].[AtencionPaso] ([Id_AtencionPaso])
GO
ALTER TABLE [dbo].[AtencionProceso] CHECK CONSTRAINT [FK_AtencionProceso_AtencionPaso]
GO
ALTER TABLE [dbo].[AtencionProceso]  WITH CHECK ADD  CONSTRAINT [FK_AtencionProceso_Proceso] FOREIGN KEY([CodProceso])
REFERENCES [dbo].[Proceso] ([Id_Proceso])
GO
ALTER TABLE [dbo].[AtencionProceso] CHECK CONSTRAINT [FK_AtencionProceso_Proceso]
GO
ALTER TABLE [dbo].[AtencionProcesoSalida]  WITH CHECK ADD  CONSTRAINT [FK_AtencionProcesoSalida_AtencionProceso] FOREIGN KEY([CodAtencionProceso])
REFERENCES [dbo].[AtencionProceso] ([Id_AtencionProceso])
GO
ALTER TABLE [dbo].[AtencionProcesoSalida] CHECK CONSTRAINT [FK_AtencionProcesoSalida_AtencionProceso]
GO
ALTER TABLE [dbo].[AtencionProcesoSalida]  WITH CHECK ADD  CONSTRAINT [FK_AtencionProcesoSalida_ProcesoSalida] FOREIGN KEY([CodProcesoSalida])
REFERENCES [dbo].[ProcesoSalida] ([Id_ProcesoSalida])
GO
ALTER TABLE [dbo].[AtencionProcesoSalida] CHECK CONSTRAINT [FK_AtencionProcesoSalida_ProcesoSalida]
GO
ALTER TABLE [dbo].[CampoLista]  WITH CHECK ADD  CONSTRAINT [FK_CampoLista_Campo] FOREIGN KEY([CodCampo])
REFERENCES [dbo].[Campo] ([Id_Campo])
GO
ALTER TABLE [dbo].[CampoLista] CHECK CONSTRAINT [FK_CampoLista_Campo]
GO
ALTER TABLE [dbo].[CuestionarioCampo]  WITH CHECK ADD  CONSTRAINT [FK_CuestionarioCampo_Campo] FOREIGN KEY([CodCampo])
REFERENCES [dbo].[Campo] ([Id_Campo])
GO
ALTER TABLE [dbo].[CuestionarioCampo] CHECK CONSTRAINT [FK_CuestionarioCampo_Campo]
GO
ALTER TABLE [dbo].[CuestionarioCampo]  WITH CHECK ADD  CONSTRAINT [FK_CuestionarioCampo_Cuestionario] FOREIGN KEY([CodCuestionario])
REFERENCES [dbo].[Cuestionario] ([Id_Cuestionario])
GO
ALTER TABLE [dbo].[CuestionarioCampo] CHECK CONSTRAINT [FK_CuestionarioCampo_Cuestionario]
GO
ALTER TABLE [dbo].[Flujo]  WITH CHECK ADD  CONSTRAINT [FK_Flujo_CategoriaFlujo] FOREIGN KEY([CodCategoriaFlujo])
REFERENCES [dbo].[CategoriaFlujo] ([Id_CategoriaFlujo])
GO
ALTER TABLE [dbo].[Flujo] CHECK CONSTRAINT [FK_Flujo_CategoriaFlujo]
GO
ALTER TABLE [dbo].[Flujo]  WITH CHECK ADD  CONSTRAINT [FK_Flujo_Paso] FOREIGN KEY([CodPaso_Inicial])
REFERENCES [dbo].[Paso] ([Id_Paso])
GO
ALTER TABLE [dbo].[Flujo] CHECK CONSTRAINT [FK_Flujo_Paso]
GO
ALTER TABLE [dbo].[FlujoPaso]  WITH CHECK ADD  CONSTRAINT [FK_FlujoPaso_Flujo] FOREIGN KEY([CodFlujo])
REFERENCES [dbo].[Flujo] ([Id_Flujo])
GO
ALTER TABLE [dbo].[FlujoPaso] CHECK CONSTRAINT [FK_FlujoPaso_Flujo]
GO
ALTER TABLE [dbo].[Paso]  WITH CHECK ADD  CONSTRAINT [FK_Paso_Cuestionario] FOREIGN KEY([CodCuestionario])
REFERENCES [dbo].[Cuestionario] ([Id_Cuestionario])
GO
ALTER TABLE [dbo].[Paso] CHECK CONSTRAINT [FK_Paso_Cuestionario]
GO
ALTER TABLE [dbo].[Paso]  WITH CHECK ADD  CONSTRAINT [FK_Paso_Proceso] FOREIGN KEY([CodProceso])
REFERENCES [dbo].[Proceso] ([Id_Proceso])
GO
ALTER TABLE [dbo].[Paso] CHECK CONSTRAINT [FK_Paso_Proceso]
GO
ALTER TABLE [dbo].[ProcesoSalida]  WITH CHECK ADD  CONSTRAINT [FK_ProcesoSalida_Proceso] FOREIGN KEY([CodProceso])
REFERENCES [dbo].[Proceso] ([Id_Proceso])
GO
ALTER TABLE [dbo].[ProcesoSalida] CHECK CONSTRAINT [FK_ProcesoSalida_Proceso]
GO
USE [master]
GO
ALTER DATABASE [Apolo] SET  READ_WRITE 
GO

´´´
