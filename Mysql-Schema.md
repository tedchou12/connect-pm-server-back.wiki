Welcome to the connect-pm-server-back wiki!

```
-- phpMyAdmin SQL Dump
-- version 4.9.3
-- https://www.phpmyadmin.net/
--
-- Host: localhost:3306
-- Generation Time: Mar 03, 2021 at 05:49 AM
-- Server version: 5.7.26
-- PHP Version: 7.4.2

SET SQL_MODE = "NO_AUTO_VALUE_ON_ZERO";
SET time_zone = "+00:00";

--
-- Database: `pm_server`
--

-- --------------------------------------------------------

--
-- Table structure for table `account`
--

CREATE TABLE `account` (
  `account_id` int(11) UNSIGNED NOT NULL,
  `account_sfdc` varchar(255) DEFAULT NULL,
  `account_name` varchar(255) DEFAULT NULL,
  `account_email` varchar(255) NOT NULL DEFAULT '',
  `account_pass` varchar(255) DEFAULT NULL,
  `account_salt` varchar(255) DEFAULT NULL,
  `account_reset` varchar(255) DEFAULT NULL,
  `account_reset_datetime` datetime DEFAULT NULL,
  `account_data` text
) ENGINE=InnoDB DEFAULT CHARSET=utf8;

--
-- Dumping data for table `account`
--

INSERT INTO `account` (`account_id`, `account_sfdc`, `account_name`, `account_email`, `account_pass`, `account_salt`, `account_reset`, `account_reset_datetime`, `account_data`) VALUES
(26, '0036D00000Hq11GQAR', 'Chou', 'hdeadmin@365cons004.onmicrosoft.com', '', '', NULL, NULL, '{\"phone\": null}'),
(27, '0036D00000HqVkOQAV', 'General', 'general@hennge.com', '', '', NULL, NULL, '{\"phone\": \"0909314818\"}'),
(28, '0036D000001S2OqQAK', 'Choui', 'ted.chou@hennge.com', '0803bcff5f472cc802e1dc7015e66092', 'ijsev9ex', '', NULL, '{\"phone\": \"+88690941888\", \"lang\": \"en\"}'),
(29, '0036D000001S8MFQA0', 'Kevin', 'kevin@hennge.com', '', '', NULL, NULL, '{\"phone\": null}'),
(30, '0036D000001S8XGQA0', 'Test', 'test@hennge.com', '', '', NULL, NULL, '{\"phone\": null}'),
(31, '0036D00000HbHNzQAN', 'Satya Nadella', 'satya_nadella@microsoft.com', '', '', NULL, NULL, '{\"phone\": null}'),
(32, '0036D00000HbL1OQAV', 'Page', 'larry_page@google.com', '', '', NULL, NULL, '{\"phone\": null}'),
(33, '0036D00000HbziFQAR', 'Yamamoto', 'yohei.yamamoto@hennge.com', '', '', NULL, NULL, '{\"phone\": \"+81 80-3518-3061\"}'),
(34, '0036D00000HbxMOQAZ', 'Jobs', 'steve@apple.com', '', '', NULL, NULL, '{\"phone\": null}'),
(35, '0036D00000Hbzj8QAB', 'Imaizumi', 'imaizumi.takeru@hennge.com', '', '', NULL, NULL, '{\"phone\": \"+81 80-3518-3062\"}'),
(36, '0036D00000HqgSRQAZ', '周', 'ted.chou@g.hde.co.jp', '', '', NULL, NULL, '{\"phone\": null}'),
(37, '0036D00000HqgkOQAR', '謙', 'chouchou@hennge.com', '', '', NULL, NULL, '{\"phone\": null}'),
(38, '0036D00000Ilt8nQAB', 'BBb', 'cons001@365cons004.hdetrial.jp', '', '', '', NULL, '{\"phone\": \"+886123123123\"}');

-- --------------------------------------------------------

--
-- Table structure for table `credential`
--

CREATE TABLE `credential` (
  `credential_id` int(1) NOT NULL,
  `credential_account` int(11) NOT NULL,
  `credential_url` text NOT NULL,
  `credential_salt` varchar(255) NOT NULL,
  `credential_username` varchar(255) NOT NULL,
  `credential_password` varchar(1024) NOT NULL DEFAULT ''
) ENGINE=InnoDB DEFAULT CHARSET=utf8;

--
-- Dumping data for table `credential`
--

INSERT INTO `credential` (`credential_id`, `credential_account`, `credential_url`, `credential_salt`, `credential_username`, `credential_password`) VALUES
(53, 38, 'https://kodama-test.jp.ngrok.io/owa', '', 'Administrator', '!Aa12345678'),
(54, 38, 'https://dev.portal.hennge.one/', '', 'ted.chou@hennge.com', '12345678');

-- --------------------------------------------------------

--
-- Table structure for table `security`
--

CREATE TABLE `security` (
  `security_id` int(1) NOT NULL,
  `security_hash` varchar(255) NOT NULL,
  `security_time` datetime NOT NULL,
  `security_used` int(11) NOT NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8;

--
-- Dumping data for table `security`
--

INSERT INTO `security` (`security_id`, `security_hash`, `security_time`, `security_used`) VALUES
(238, 'oomg1wzsagrpmkfnhd5ghgk5jxf8p4nf', '2021-03-02 12:45:28', 0),
(239, 'fb45x8x287s382q1faekqpsps0e2o26w', '2021-03-02 12:45:41', 0),
(240, '6z8voqy8zlhzs8l9eqyplj71momhovb3', '2021-03-02 12:45:42', 0),
(241, 'aqov0hb59m4tstflrx49omrnbfhcv1a0', '2021-03-02 13:21:37', 0),
(242, '4tqtefv5rfvnd2jpz8puldb1ph8rne6u', '2021-03-02 13:22:27', 0),
(243, 'cg4nt7xt8tw583qde5b4vioviijfbv2q', '2021-03-02 13:22:46', 0),
(244, 'rsjtnyfm503y5iaj3x3vfqzwf8bdq2is', '2021-03-02 13:24:36', 0),
(245, 'm3pd57riv22a08pxy716vjip9c2q0at0', '2021-03-02 13:25:13', 0),
(246, 'gbluoaikhmxbxamziyh63mpleg4amn5u', '2021-03-02 13:29:12', 1),
(247, 'npteitr5d3p83uwsjyn6ts1rqsuvqn4z', '2021-03-02 13:29:15', 1),
(248, 'c58pox2q54dba0fpt5hagr09auta67hq', '2021-03-02 13:29:16', 1),
(249, 'ftxkcgkih9mniqju8i1bzmc544jwmzta', '2021-03-02 13:32:43', 1),
(250, 'xeaigjspkzkfjivkjpjlyxovqkcecmuh', '2021-03-02 13:32:44', 1),
(251, 'xjqvwlv1940hc3i01wc6gtjacms8gdkl', '2021-03-02 13:32:57', 1),
(252, 'dnvgxgqvoyug9ecornfi3wm2tj7h20fu', '2021-03-02 13:32:58', 1),
(253, 'kej3p2gsh3ka5dh640j0pdm0npsflkfj', '2021-03-02 13:32:58', 1),
(254, '4yhd6n2l5iqtla7cz85qmx0uupvdrjcd', '2021-03-02 13:32:59', 0),
(255, '06upe7eboiyvqyosm1tiql7p7q4m720q', '2021-03-02 13:33:24', 0),
(256, '07iupsfz66ywhml5xwbrwnyr033m8zok', '2021-03-02 13:33:37', 0),
(257, 'yvd9jx0p7rpqpw2sqcp20l3xt2spdjnm', '2021-03-02 13:33:40', 0),
(258, '1rbf0dccat9ktdet2e3zgd6gkeo220tk', '2021-03-02 14:03:24', 0),
(259, 'oiwnsqxktgai7znvmauooozmqouc1d8q', '2021-03-02 14:03:39', 0),
(260, 'sm6w8eh3lg8ejo1zscockk5gosv6q88d', '2021-03-02 14:04:40', 0),
(261, 'nzjhzva3k330b6xnhg6hf1bkyeiib07f', '2021-03-02 14:06:25', 0),
(262, 'bpzl5k0oq0e1e3uu7o0iiozvjnn2jxfi', '2021-03-02 14:18:37', 0),
(263, 'ufs7zulw6kle02b8nsq8668pbpzx4zib', '2021-03-02 14:18:50', 0),
(264, '3eje877tim0t9esbeaxn65lnh5zhgf4k', '2021-03-02 14:41:27', 0),
(265, 'ooueetjkwv6zmlii8162skxi280wvci7', '2021-03-02 14:42:00', 0),
(266, '51wyv0b2zfrm0l23hiwrgy7q7spz7zv4', '2021-03-02 14:42:01', 0),
(267, '59cr6zm8tmy0y8unaa023d5hh2lbe16a', '2021-03-02 14:43:13', 0),
(268, 'fclmwko1s25rjuu9ujwnpudma3piszgd', '2021-03-02 16:24:16', 0),
(269, '03t6lfbs23lz80l7fd0bsi94lk7mdw4r', '2021-03-02 16:24:18', 0),
(270, 'seurwqlazpwn8mmpvzrc229cwm2x841l', '2021-03-02 17:32:25', 0),
(271, 'dx9up1irkkscmgvcdw672gso7s2e1ur9', '2021-03-02 17:33:32', 0),
(272, 'obv2zqpvx6nijalgh6tktmdsuqozq1i8', '2021-03-02 17:33:55', 0),
(273, 'l8ckt4hizoq7098jd6wex6nb146prxse', '2021-03-02 17:48:31', 0),
(274, 'yh6psi3p5iuu11p9gjd4z1yo2e62rkby', '2021-03-02 17:48:33', 0),
(275, '9sk28sqbqvifegb3bdimbgvcsli5xh7f', '2021-03-02 17:58:08', 0),
(276, 'ap3skrdeeq9e4z61gpxtuq6viblseypf', '2021-03-02 17:58:23', 0),
(277, 'd04yq5qymlneo3pozdlr0hb9szrz9m8g', '2021-03-02 18:16:25', 0);

-- --------------------------------------------------------

--
-- Table structure for table `session`
--

CREATE TABLE `session` (
  `session_id` int(1) UNSIGNED NOT NULL,
  `session_hash` varchar(255) DEFAULT NULL,
  `session_user` int(11) DEFAULT NULL,
  `session_time` datetime DEFAULT NULL,
  `session_logout` int(1) NOT NULL DEFAULT '0'
) ENGINE=InnoDB DEFAULT CHARSET=utf8;

--
-- Dumping data for table `session`
--

INSERT INTO `session` (`session_id`, `session_hash`, `session_user`, `session_time`, `session_logout`) VALUES
(121, '0i6lnd8qp15kiaynwf2d7zkvb82mpeur', 38, '2021-03-02 14:43:14', 1),
(122, 'onpmunderoho8wod3btnf5j3ys1fmdwy', 38, '2021-03-02 17:21:43', 1),
(123, 'tttr881m4iurjqcudqqklgw7ld4k48wt', 38, '2021-03-02 17:58:20', 1),
(124, 'kjytwk3com45tqh0c59ollsudpjqgvi3', 38, '2021-03-02 17:58:32', 0),
(125, 'fg30b5nxx26b6cqsti0wpjdc29l5kd30', 38, '2021-03-02 19:04:23', 0),
(126, 'vpz55h44rcyc623j96ocjwak3n3ljm99', 38, '2021-03-02 19:04:38', 0),
(127, 'a4j1qa983o1u5x9sgos9w25mtecy77ip', 38, '2021-03-02 19:05:16', 0),
(128, 'nm86udhetc2ep2hvyhud4lnguhzxrpeh', 38, '2021-03-02 19:05:52', 0),
(129, '3js1wu4vkzz3dfax6uvn0wh8o8tka7aj', 38, '2021-03-02 19:08:51', 0),
(130, 'yxvuamukceb5yuwvqayeh760a22157x7', 38, '2021-03-02 19:34:22', 0),
(131, 'l6iry6dypjz29j7tj4xd4i32wpb9j67w', 38, '2021-03-02 19:34:30', 0),
(132, 'kp9ddl4x6h5fjwbzfphsoqutkrcita92', 38, '2021-03-02 19:34:47', 0),
(133, 'kihnomonj6av0jg8bsia7grnex9ir0zo', 38, '2021-03-02 19:47:09', 0),
(134, '2m8mk2t56ok9zbgal39ihbed9w28f714', 38, '2021-03-02 20:12:07', 0),
(135, 'u653tj405ii78aljvwmfsljqh3veraj3', 38, '2021-03-02 20:12:35', 0),
(136, 'ugwhaserknkgpa0g3iw4y60934es5vf7', 38, '2021-03-02 20:13:19', 0),
(137, 'f7sejeluv7psz73jw9xxtsq8aaq1ehbg', 38, '2021-03-02 20:13:21', 0),
(138, 'nw9sh48oe8jfudbsoaso7kd7c76p121v', 38, '2021-03-02 20:13:24', 0),
(139, '8era8hct7ytzd9g0ty71ap4y36nfzwcm', 38, '2021-03-02 20:13:38', 0),
(140, 'pezbg4tu1hksrcs87p3zg3g2dvectxao', 38, '2021-03-02 20:13:40', 0),
(141, 'ie09tyv5vrh8qxp39du9lago4xj8c5xt', 38, '2021-03-02 20:13:48', 0),
(142, 'ekxu7o15xgs74dfmi5pzv0u953ti4f76', 38, '2021-03-02 20:14:47', 0),
(143, 'jkszahgd6aaqjxhjfsvwn1sdtulv9f8s', 38, '2021-03-02 20:14:52', 0),
(144, 'pju9oosd1m8tcjez1uyngzycmt8po9on', 38, '2021-03-02 20:14:53', 0),
(145, 'a134t9j6pjl97aupvxeoq8zvla3u68d2', 38, '2021-03-02 20:14:53', 0),
(146, 'eimdtq13ujuovgnqcfev8npu1xd4g7of', 38, '2021-03-02 20:14:54', 0),
(147, 'cvymoxxa6qiqg9hfqu6p7lgp987nvhsp', 38, '2021-03-02 20:14:57', 0),
(148, '0pupl15blgkmfep3c0j9zpk2s444mr4v', 38, '2021-03-02 20:15:02', 0),
(149, 'jxfphhjit9ir75vlyu07bhrwujmcy2tk', 38, '2021-03-02 20:16:33', 0),
(150, 'taruhedfpibjncrrmcdv1vmyu9c2w9hd', 38, '2021-03-02 20:36:26', 0),
(151, 'wlq4hwey079k76dhnol64bby72fi1785', 38, '2021-03-03 10:40:06', 0),
(152, 'w1nqahkhkvfq3ninv8k7cc8x8d8o6u0m', 38, '2021-03-03 10:58:09', 0),
(153, '553xva33magxm8wuz2d5ez5mlleoidw4', 38, '2021-03-03 11:00:18', 0),
(154, 'i47halccf241ejx8ih7wbrbhpb3wl5ha', 38, '2021-03-03 11:00:28', 0),
(155, '0dwwmuc4hh2wyyirm2y8zpwktxjyrlhb', 38, '2021-03-03 11:00:32', 0),
(156, 'nesnwxivlt4q7jgxaz6iar7n8s532sm8', 38, '2021-03-03 11:00:38', 0),
(157, '197r6a54t8qs9bnbiismk4xk5lwe3w68', 38, '2021-03-03 12:12:34', 0),
(158, '4jzzgy4ansbf7dfsfr3ceqluphw2bqpu', 38, '2021-03-03 12:52:17', 0),
(159, 'qi7djjhdyvl2fpd7xi4bxnjbuzr3bn4j', 38, '2021-03-03 13:09:13', 0),
(160, '0lejqeuypr27jcycmoezn40ymege63od', 38, '2021-03-03 13:12:43', 0);

-- --------------------------------------------------------

--
-- Table structure for table `tenant`
--

CREATE TABLE `tenant` (
  `tenant_id` varchar(255) NOT NULL,
  `tenant_sfdc` varchar(255) NOT NULL,
  `tenant_domain` varchar(255) NOT NULL,
  `tenant_name` varchar(255) NOT NULL,
  `tenant_status` varchar(255) NOT NULL,
  `tenant_domains` text,
  `tenant_licenses` text
) ENGINE=InnoDB DEFAULT CHARSET=utf8;

--
-- Indexes for dumped tables
--

--
-- Indexes for table `account`
--
ALTER TABLE `account`
  ADD PRIMARY KEY (`account_id`),
  ADD UNIQUE KEY `account_email` (`account_email`),
  ADD UNIQUE KEY `account_sfdc` (`account_sfdc`);

--
-- Indexes for table `credential`
--
ALTER TABLE `credential`
  ADD PRIMARY KEY (`credential_id`);

--
-- Indexes for table `security`
--
ALTER TABLE `security`
  ADD PRIMARY KEY (`security_id`),
  ADD UNIQUE KEY `security_hash` (`security_hash`);

--
-- Indexes for table `session`
--
ALTER TABLE `session`
  ADD PRIMARY KEY (`session_id`);

--
-- AUTO_INCREMENT for dumped tables
--

--
-- AUTO_INCREMENT for table `credential`
--
ALTER TABLE `credential`
  MODIFY `credential_id` int(1) NOT NULL AUTO_INCREMENT, AUTO_INCREMENT=55;

--
-- AUTO_INCREMENT for table `security`
--
ALTER TABLE `security`
  MODIFY `security_id` int(1) NOT NULL AUTO_INCREMENT, AUTO_INCREMENT=278;

--
-- AUTO_INCREMENT for table `session`
--
ALTER TABLE `session`
  MODIFY `session_id` int(1) UNSIGNED NOT NULL AUTO_INCREMENT, AUTO_INCREMENT=161;
```