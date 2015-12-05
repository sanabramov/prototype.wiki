During the server start process ("hybrisserver.[bat|sh]" command) you can see such a log:

> INFO  [localhost-startStop-1] [hybrisserver] ---------------------------------------------------------------
> INFO  [localhost-startStop-1] [Licence] ##########################################################################
> INFO  [localhost-startStop-1] [Licence] This Hybris licence is only for demo or develop usage and is valid for 30 days.
> INFO  [localhost-startStop-1] [Licence] After this time you have to reinitialize database to continue your work.
> INFO  [localhost-startStop-1] [Licence] Remaining days ====> -123
> INFO  [localhost-startStop-1] [Licence] ##########################################################################
> *** LICENSE VERIFICATION HAS FAILED! *****************************************************************
> Your demo/develop license has expired, it is valid only for 30 days. If you're using develop licence you need to reinitialize database to continue your work.
> **************************************************************

To obtain license download hybrislicence.jar from https://download.hybris.com/licence/ and put to YOURPATH/config/license.