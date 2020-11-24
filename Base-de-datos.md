-- phpMyAdmin SQL Dump
-- version 4.8.4
-- https://www.phpmyadmin.net/
--
-- Host: b97yspor7tlbtwxqgixu-mysql.services.clever-cloud.com:3306
-- Generation Time: Nov 24, 2020 at 09:34 PM
-- Server version: 8.0.15-5
-- PHP Version: 7.2.34

SET SQL_MODE = "NO_AUTO_VALUE_ON_ZERO";
SET AUTOCOMMIT = 0;
START TRANSACTION;
SET time_zone = "+00:00";


/*!40101 SET @OLD_CHARACTER_SET_CLIENT=@@CHARACTER_SET_CLIENT */;
/*!40101 SET @OLD_CHARACTER_SET_RESULTS=@@CHARACTER_SET_RESULTS */;
/*!40101 SET @OLD_COLLATION_CONNECTION=@@COLLATION_CONNECTION */;
/*!40101 SET NAMES utf8mb4 */;

--
-- Database: `b97yspor7tlbtwxqgixu`
--

-- --------------------------------------------------------

--
-- Table structure for table `Director_De_Grupo`
--

CREATE TABLE `Director_De_Grupo` (
  `Ced_Director` int(11) NOT NULL,
  `Nombre_Completo` varchar(250) NOT NULL,
  `Cod_Grupo` int(11) NOT NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8;

-- --------------------------------------------------------

--
-- Table structure for table `Estudiante`
--

CREATE TABLE `Estudiante` (
  `TI_Estudiante` int(11) NOT NULL,
  `Grupo` varchar(250) NOT NULL,
  `Nombre_Acudiente` varchar(250) NOT NULL,
  `Nombre_Completo` varchar(250) NOT NULL,
  `Direccion_Acudiente` varchar(250) NOT NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8;

-- --------------------------------------------------------

--
-- Table structure for table `Institucion`
--

CREATE TABLE `Institucion` (
  `Cod_IE` int(11) NOT NULL,
  `Nombre_IE` varchar(250) NOT NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8;

-- --------------------------------------------------------

--
-- Table structure for table `Prestamo`
--

CREATE TABLE `Prestamo` (
  `Cod_Prestamo` int(11) NOT NULL,
  `TI_Estudiante` int(11) NOT NULL,
  `Grupo` varchar(250) NOT NULL,
  `Direccion_Residencia` varchar(250) NOT NULL,
  `Fecha_Entrega` varchar(250) NOT NULL,
  `Fecha_Retorno` varchar(250) NOT NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8;

--
-- Indexes for dumped tables
--

--
-- Indexes for table `Director_De_Grupo`
--
ALTER TABLE `Director_De_Grupo`
  ADD PRIMARY KEY (`Ced_Director`);

--
-- Indexes for table `Estudiante`
--
ALTER TABLE `Estudiante`
  ADD PRIMARY KEY (`TI_Estudiante`);

--
-- Indexes for table `Institucion`
--
ALTER TABLE `Institucion`
  ADD PRIMARY KEY (`Cod_IE`);

--
-- Indexes for table `Prestamo`
--
ALTER TABLE `Prestamo`
  ADD PRIMARY KEY (`Cod_Prestamo`);

--
-- AUTO_INCREMENT for dumped tables
--

--
-- AUTO_INCREMENT for table `Institucion`
--
ALTER TABLE `Institucion`
  MODIFY `Cod_IE` int(11) NOT NULL AUTO_INCREMENT;

--
-- AUTO_INCREMENT for table `Prestamo`
--
ALTER TABLE `Prestamo`
  MODIFY `Cod_Prestamo` int(11) NOT NULL AUTO_INCREMENT;
COMMIT;

/*!40101 SET CHARACTER_SET_CLIENT=@OLD_CHARACTER_SET_CLIENT */;
/*!40101 SET CHARACTER_SET_RESULTS=@OLD_CHARACTER_SET_RESULTS */;
/*!40101 SET COLLATION_CONNECTION=@OLD_COLLATION_CONNECTION */;
