Welcome to the Eight-Text wiki!
<%@ Page Title="" Language="C#" MasterPageFile="~/MasterPage/Main.master" AutoEventWireup="true" CodeFile="Test2aspx.aspx.cs" Inherits="Test_Test2aspx" %>

<asp:Content ID="Content1" ContentPlaceHolderID="head" Runat="Server">
</asp:Content>
<asp:Content ID="Content2" ContentPlaceHolderID="ContentPlaceHolder1" Runat="Server">
    <table border="1" style="border-color: black;">
        <tr>
            <td style="border-color: black;">性別
            </td>
            <td style="border-color: black;">
                <asp:DropDownList ID="ddlSex" runat="server">
                    <asp:ListItem Value="1">男</asp:ListItem>
                    <asp:ListItem Value="2">女</asp:ListItem>
                </asp:DropDownList>
            </td>
        </tr>
        <tr>
            <td style="border-color: black;">出生年
            </td>
            <td style="border-color: black;">
                <asp:DropDownList ID="ddlYear" runat="server" AutoPostBack="True" OnSelectedIndexChanged="ddlMonth_SelectedIndexChanged"></asp:DropDownList>
            </td>
        </tr>
        <tr>
            <td style="border-color: black;">出生月
            </td>
            <td style="border-color: black;">
                <asp:DropDownList ID="ddlMonth" runat="server" AutoPostBack="True" OnSelectedIndexChanged="ddlMonth_SelectedIndexChanged"></asp:DropDownList>
            </td>
        </tr>
        <tr>
            <td style="border-color: black;">出生日
            </td>
            <td style="border-color: black;">
                <asp:DropDownList ID="ddlDay" runat="server"></asp:DropDownList>
            </td>
        </tr>
        <tr>
            <td style="border-color: black;">出生時間
            </td>
            <td style="border-color: black;">
                <asp:DropDownList ID="ddlHour" runat="server"></asp:DropDownList>:
                <asp:DropDownList ID="ddlMinute" runat="server"></asp:DropDownList>
            </td>
        </tr>
        <tr>
            <td colspan="2" style="text-align:center;">
                <asp:Button ID="btnRun" runat="server" Text="執行" OnClientClick="showProgressBar();" OnClick="btnRun_Click" />
            </td>
        </tr>
    </table>
    <br /><br />
    <asp:Panel ID="pnlEightTxt" runat="server" Visible="false">
        <table border="1" style="border-color: black;">
        <tr>
            <td style="border-color: black;">
                <asp:Label ID="LabelE7" runat="server" Text=""></asp:Label>
            </td>
            <td style="border-color: black;">
                <asp:Label ID="LabelE5" runat="server" Text=""></asp:Label>
            </td>
            <td style="border-color: black;">
                <asp:Label ID="LabelE3" runat="server" Text=""></asp:Label>
            </td>
            <td style="border-color: black;">
                <asp:Label ID="LabelE1" runat="server" Text=""></asp:Label>
            </td>
        </tr>
        <tr>
            <td style="border-color: black;">
                <asp:Label ID="LabelE8" runat="server" Text=""></asp:Label>
            </td>
            <td style="border-color: black;">
                <asp:Label ID="LabelE6" runat="server" Text=""></asp:Label>
            </td>
            <td style="border-color: black;">
                <asp:Label ID="LabelE4" runat="server" Text=""></asp:Label>
            </td>
            <td style="border-color: black;">
                <asp:Label ID="LabelE2" runat="server" Text=""></asp:Label>
            </td>
        </tr>
    </table>
    <br /><br />
    <table border="1" style="border-color: black;">
        <tr>
            <td style="border-color: black;">
                <asp:Label ID="LabelN8" runat="server" Text=""></asp:Label>
            </td>
            <td style="border-color: black;">
                <asp:Label ID="LabelN7" runat="server" Text=""></asp:Label>
            </td>
            <td style="border-color: black;">
                <asp:Label ID="LabelN6" runat="server" Text=""></asp:Label>
            </td>
            <td style="border-color: black;">
                <asp:Label ID="LabelN5" runat="server" Text=""></asp:Label>
            </td>
            <td style="border-color: black;">
                <asp:Label ID="LabelN4" runat="server" Text=""></asp:Label>
            </td>
            <td style="border-color: black;">
                <asp:Label ID="LabelN3" runat="server" Text=""></asp:Label>
            </td>
            <td style="border-color: black;">
                <asp:Label ID="LabelN2" runat="server" Text=""></asp:Label>
            </td>
            <td style="border-color: black;">
                <asp:Label ID="LabelN1" runat="server" Text=""></asp:Label>
            </td>
        </tr>
        <tr>
            <td style="border-color: black;">
                <asp:Label ID="LabelB15" runat="server" Text=""></asp:Label>
            </td>
            <td style="border-color: black;">
                <asp:Label ID="LabelB13" runat="server" Text=""></asp:Label>
            </td>
            <td style="border-color: black;">
                <asp:Label ID="LabelB11" runat="server" Text=""></asp:Label>
            </td>
            <td style="border-color: black;">
                <asp:Label ID="LabelB9" runat="server" Text=""></asp:Label>
            </td>
            <td style="border-color: black;">
                <asp:Label ID="LabelB7" runat="server" Text=""></asp:Label>
            </td>
            <td style="border-color: black;">
                <asp:Label ID="LabelB5" runat="server" Text=""></asp:Label>
            </td>
            <td style="border-color: black;">
                <asp:Label ID="LabelB3" runat="server" Text=""></asp:Label>
            </td>
            <td style="border-color: black;">
                <asp:Label ID="LabelB1" runat="server" Text=""></asp:Label>
            </td>
        </tr>
        <tr>
            <td style="border-color: black;">
                <asp:Label ID="LabelB16" runat="server" Text=""></asp:Label>
            </td>
            <td style="border-color: black;">
                <asp:Label ID="LabelB14" runat="server" Text=""></asp:Label>
            </td>
            <td style="border-color: black;">
                <asp:Label ID="LabelB12" runat="server" Text=""></asp:Label>
            </td>
            <td style="border-color: black;">
                <asp:Label ID="LabelB10" runat="server" Text=""></asp:Label>
            </td>
            <td style="border-color: black;">
                <asp:Label ID="LabelB8" runat="server" Text=""></asp:Label>
            </td>
            <td style="border-color: black;">
                <asp:Label ID="LabelB6" runat="server" Text=""></asp:Label>
            </td>
            <td style="border-color: black;">
                <asp:Label ID="LabelB4" runat="server" Text=""></asp:Label>
            </td>
            <td style="border-color: black;">
                <asp:Label ID="LabelB2" runat="server" Text=""></asp:Label>
            </td>
        </tr>
    </table>
    </asp:Panel>
</asp:Content>


using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;
using System.Web.UI;
using System.Web.UI.WebControls;

public partial class Test_Test2aspx : System.Web.UI.Page
{
    #region Event Handle

    /// <summary>
    /// Page_Load
    /// </summary>
    /// <param name="sender"></param>
    /// <param name="e"></param>
    protected void Page_Load(object sender, EventArgs e)
    {
        if (!IsPostBack)
        {
            GetYearList();
            GetMonthList();
            GetDayList(null, null);
            GetHourList();
            GetMinuteList();
        }
    }

    protected void ddlMonth_SelectedIndexChanged(object sender, EventArgs e)
    {
        GetDayList(ddlYear.SelectedValue, ddlMonth.SelectedValue);
    }

    protected void btnRun_Click(object sender, EventArgs e)
    {
        #region Get Eight Text

        string tStr = string.Empty;
        int iS = 0, num = 0;
        iS = int.Parse(ddlYear.SelectedValue);
        tStr = ddlYear.SelectedValue.Substring(ddlYear.SelectedValue.Length - 1, 1);
        num = int.Parse(ddlYear.SelectedValue) % 12;

        LabelE1.Text = GetYearT(tStr);
        LabelE2.Text = GetYearD(num.ToString());
        LabelE4.Text = GetMonthD(iS.ToString(), ddlMonth.SelectedValue, ddlDay.SelectedValue, ddlHour.SelectedValue, ddlMinute.SelectedValue);
        LabelE3.Text = GetMonthT(LabelE1.Text, LabelE4.Text);

        if (LabelE4.Text == "丑")
        {
            int iS2 = iS - 1;
            tStr = iS2.ToString().Substring(iS2.ToString().Length - 1, 1);
            num = iS2 % 12;

            LabelE1.Text = GetYearT(tStr);
            LabelE2.Text = GetYearD(num.ToString());
            LabelE3.Text = GetMonthT(LabelE1.Text, LabelE4.Text);
        }

        string tDayStr = string.Empty, dDayStr = string.Empty;
        GetDay(iS.ToString(), ddlMonth.SelectedValue, ddlDay.SelectedValue, ref tDayStr, ref dDayStr);
        LabelE5.Text = tDayStr;
        LabelE6.Text = dDayStr;
        LabelE8.Text = GetTimeD(iS.ToString(), ddlMonth.SelectedValue, ddlDay.SelectedValue, ddlHour.SelectedValue, ddlMinute.SelectedValue);
        LabelE7.Text = GetTimeT(LabelE5.Text, LabelE8.Text);

        #endregion

        #region Get Dayun
        bool isBack = false;
        int iYearT = GetTNum(LabelE1.Text);
        int iMonthT = GetTNum(LabelE3.Text);
        int iMonthD = GetDNum(LabelE4.Text);

        if (ddlSex.SelectedValue == "1")
        {
            if (CheckOddNumber(iMonthT))
                isBack = true;
        }
        else
        {
            if (!CheckOddNumber(iMonthT))
                isBack = true;
        }

        GetTex(iMonthT, iMonthD, isBack, this.Page.Controls);
        GetN(ddlYear.SelectedValue, ddlMonth.SelectedValue, ddlDay.SelectedValue, isBack);
        #endregion

        pnlEightTxt.Visible = true;
    }

    #endregion

    #region Private function

    #region Get DropDownList
    
    private void GetYearList()
    {
        ddlYear.Items.Clear();
        int nowYear = DateTime.Now.Year;
        

        for (int i = nowYear; i <= nowYear && i > 1900; i--)
        {
            if (i == 0)
                break;

            ListItem li = new ListItem();
            li.Text = li.Value = i.ToString();
            ddlYear.Items.Add(li);
        }
    }

    private void GetMonthList()
    {
        ddlMonth.Items.Clear();

        for (int i = 1; i <= 12; i++)
        {
            ListItem li = new ListItem();
            li.Text = li.Value = i.ToString();
            ddlMonth.Items.Add(li);
        }
    }

    private void GetDayList(string year = null, string month = null)
    {
        int iYear = 0, iRunNum = 0;
        bool bRunMonth = false;

        if (!string.IsNullOrEmpty(year))
        {
            iYear = int.Parse(year);

            if (iYear % 4 == 0)
                bRunMonth = true;
        }

        if (month == "4" || month == "6" || month == "9" || month == "11")
        {
            iRunNum = 30;
        }
        else if (month == "2")
        {
            if (bRunMonth)
                iRunNum = 29;
            else
                iRunNum = 28;
        }
        else
        {
            iRunNum = 31;
        }

        ddlDay.Items.Clear();

        for (int i = 1; i <= iRunNum; i++)
        {
            string iStr = i.ToString();
            if (iStr.Length == 1)
                iStr = "0" + iStr;

            ListItem li = new ListItem();
            li.Text = li.Value = iStr.ToString();
            ddlDay.Items.Add(li);
        }
    }

    private void GetHourList()
    {
        ddlHour.Items.Clear();

        for (int i = 0; i <= 23; i++)
        {
            string iStr = i.ToString();
            if (iStr.Length == 1)
                iStr = "0" + iStr;

            ListItem li = new ListItem();
            li.Text = li.Value = iStr.ToString();
            ddlHour.Items.Add(li);
        }
    }

    private void GetMinuteList()
    {
        ddlMinute.Items.Clear();

        for (int i = 0; i <= 59; i++)
        {
            string iStr = i.ToString();
            if (iStr.Length == 1)
                iStr = "0" + iStr;

            ListItem li = new ListItem();
            li.Text = li.Value = iStr.ToString();
            ddlMinute.Items.Add(li);
        }
    }

    #endregion

    #region Get Eight Text

    private string GetYearT(string tStr)
    {
        string result = string.Empty;
        switch (tStr)
        {
            case "1":
                result = "辛";
                break;
            case "2":
                result = "壬";
                break;
            case "3":
                result = "癸";
                break;
            case "4":
                result = "甲";
                break;
            case "5":
                result = "乙";
                break;
            case "6":
                result = "丙";
                break;
            case "7":
                result = "丁";
                break;
            case "8":
                result = "戊";
                break;
            case "9":
                result = "己";
                break;
            case "0":
                result = "庚";
                break;
        }

        return result;
    }

    private string GetYearD(string dStr)
    {
        string result = string.Empty;
        switch (dStr)
        {
            case "4":
                result = "子";
                break;
            case "5":
                result = "丑";
                break;
            case "6":
                result = "寅";
                break;
            case "7":
                result = "卯";
                break;
            case "8":
                result = "辰";
                break;
            case "9":
                result = "巳";
                break;
            case "10":
                result = "午";
                break;
            case "11":
                result = "未";
                break;
            case "0":
                result = "申";
                break;
            case "1":
                result = "酉";
                break;
            case "2":
                result = "戌";
                break;
            case "3":
                result = "亥";
                break;
        }

        return result;
    }

    private string GetMonthT(string yTStr, string dStr)
    {
        string result = string.Empty, tStr = string.Empty;
        if (yTStr == "甲" || yTStr == "己")
        {
            tStr = "丙";
        }
        else if (yTStr == "乙" || yTStr == "庚")
        {
            tStr = "戊";
        }
        else if (yTStr == "丙" || yTStr == "辛")
        {
            tStr = "庚";
        }
        else if (yTStr == "丁" || yTStr == "壬")
        {
            tStr = "壬";
        }
        else if (yTStr == "戊" || yTStr == "癸")
        {
            tStr = "甲";
        }

        result = GetMonthTTxt(tStr, dStr);

        return result;
    }

    private string GetMonthTTxt(string tStr, string dStr)
    {
        string result = string.Empty;
        int iDDefault = 3;
        int iT = GetTNum(tStr);
        int iD = GetDNum(dStr);

        for (int i = 1; i <= 12; i++)
        {
            if (iT > 10)
                iT = 1;

            if (iDDefault > 12)
                iDDefault = 1;

            if (iDDefault == iD)
                break;
            iT++;
            iDDefault++;
        }

        result = GetT(iT.ToString());

        return result;
    }

    private string GetMonthD(string year, string month, string day, string hour, string minute)
    {
        string result = string.Empty;
        DateTime cDate = Convert.ToDateTime(year + "/" + month + "/" + day + " " + hour + ":" + minute);

        if (Convert.ToDateTime(year + "/2/4 00:00") <= cDate && cDate < Convert.ToDateTime(year + "/3/6 00:00"))
        {
            result = "寅";
        }
        else if (Convert.ToDateTime(year + "/3/6 00:00") <= cDate && cDate < Convert.ToDateTime(year + "/4/5 00:00"))
        {
            result = "卯";
        }
        else if (Convert.ToDateTime(year + "/4/5 00:00") <= cDate && cDate < Convert.ToDateTime(year + "/5/6 00:00"))
        {
            result = "辰";
        }
        else if (Convert.ToDateTime(year + "/5/6 00:00") <= cDate && cDate < Convert.ToDateTime(year + "/6/6 00:00"))
        {
            result = "巳";
        }
        else if (Convert.ToDateTime(year + "/6/6 00:00") <= cDate && cDate < Convert.ToDateTime(year + "/7/7 00:00"))
        {
            result = "午";
        }
        else if (Convert.ToDateTime(year + "/7/7 00:00") <= cDate && cDate < Convert.ToDateTime(year + "/8/8 00:00"))
        {
            result = "未";
        }
        else if (Convert.ToDateTime(year + "/8/8 00:00") <= cDate && cDate < Convert.ToDateTime(year + "/9/8 00:00"))
        {
            result = "申";
        }
        else if (Convert.ToDateTime(year + "/9/8 00:00") <= cDate && cDate < Convert.ToDateTime(year + "/10/8 00:00"))
        {
            result = "酉";
        }
        else if (Convert.ToDateTime(year + "/10/8 00:00") <= cDate && cDate < Convert.ToDateTime(year + "/11/8 00:00"))
        {
            result = "戌";
        }
        else if (Convert.ToDateTime(year + "/11/8 00:00") <= cDate && cDate < Convert.ToDateTime(year + "/12/7 00:00"))
        {
            result = "亥";
        }
        else if (Convert.ToDateTime(year + "/12/7 00:00").AddYears(-1) <= cDate && cDate < Convert.ToDateTime(year + "/1/6 00:00"))
        {
            result = "子";
        }
        else if (Convert.ToDateTime(year + "/1/6 00:00") <= cDate && cDate < Convert.ToDateTime(year + "/2/4 00:00"))
        {
            result = "丑";
        }

        return result;
    }

    private void GetDay(string year, string month, string day, ref string tStr, ref string dStr)
    {
        string result = string.Empty;
        int iYear = int.Parse(year);
        DateTime firstDate = Convert.ToDateTime(year + "/1/1");
        DateTime cDate = Convert.ToDateTime(year + "/" + month + "/" + day);
        TimeSpan ts = cDate - firstDate;
        int totalDays = Convert.ToInt32(ts.TotalDays);
        double tdDouble = (iYear - 1900) * 5.25 + (totalDays + 1) + 9.25;
        tdDouble = Math.Round(tdDouble, MidpointRounding.AwayFromZero);

        int iTD = Convert.ToInt32(tdDouble) % 60;
        string iTStr = iTD.ToString().Substring(iTD.ToString().Length - 1, 1);
        tStr = GetT(iTStr);
        int iD = 0;

        if (iTD > 12)
        {
            iD = iTD % 12;
        }
        else
        {
            iD = iTD;
        }
        dStr = GetD(iD.ToString());
    }

    private string GetTimeD(string year, string month, string day, string hour, string minute)
    {
        string result = string.Empty;
        string ymdStr = year + "/" + month + "/" + day + " ";
        DateTime cDate = Convert.ToDateTime(ymdStr + hour + ":" + minute);

        if (Convert.ToDateTime(ymdStr + "01:00") <= cDate && cDate < Convert.ToDateTime(ymdStr + "03:00"))
        {
            result = "丑";
        }
        else if (Convert.ToDateTime(ymdStr + "03:00") <= cDate && cDate < Convert.ToDateTime(ymdStr + "05:00"))
        {
            result = "寅";
        }
        else if (Convert.ToDateTime(ymdStr + "05:00") <= cDate && cDate < Convert.ToDateTime(ymdStr + "07:00"))
        {
            result = "卯";
        }
        else if (Convert.ToDateTime(ymdStr + "07:00") <= cDate && cDate < Convert.ToDateTime(ymdStr + "09:00"))
        {
            result = "辰";
        }
        else if (Convert.ToDateTime(ymdStr + "09:00") <= cDate && cDate < Convert.ToDateTime(ymdStr + "11:00"))
        {
            result = "巳";
        }
        else if (Convert.ToDateTime(ymdStr + "11:00") <= cDate && cDate < Convert.ToDateTime(ymdStr + "13:00"))
        {
            result = "午";
        }
        else if (Convert.ToDateTime(ymdStr + "13:00") <= cDate && cDate < Convert.ToDateTime(ymdStr + "15:00"))
        {
            result = "未";
        }
        else if (Convert.ToDateTime(ymdStr + "15:00") <= cDate && cDate < Convert.ToDateTime(ymdStr + "17:00"))
        {
            result = "申";
        }
        else if (Convert.ToDateTime(ymdStr + "17:00") <= cDate && cDate < Convert.ToDateTime(ymdStr + "19:00"))
        {
            result = "酉";
        }
        else if (Convert.ToDateTime(ymdStr + "19:00") <= cDate && cDate < Convert.ToDateTime(ymdStr + "21:00"))
        {
            result = "戌";
        }
        else if (Convert.ToDateTime(ymdStr + "21:00") <= cDate && cDate < Convert.ToDateTime(ymdStr + "23:00"))
        {
            result = "亥";
        }
        else if (Convert.ToDateTime(ymdStr + "23:00") <= cDate.AddDays(1) && cDate < Convert.ToDateTime(ymdStr + "01:00"))
        {
            result = "子";
        }

        return result;
    }

    private string GetTimeT(string yTStr, string dStr)
    {
        string result = string.Empty, tStr = string.Empty;
        if (yTStr == "甲" || yTStr == "己")
        {
            tStr = "甲";
        }
        else if (yTStr == "乙" || yTStr == "庚")
        {
            tStr = "丙";
        }
        else if (yTStr == "丙" || yTStr == "辛")
        {
            tStr = "戊";
        }
        else if (yTStr == "丁" || yTStr == "壬")
        {
            tStr = "庚";
        }
        else if (yTStr == "戊" || yTStr == "癸")
        {
            tStr = "壬";
        }

        result = GetTimeTTxt(tStr, dStr);

        return result;
    }

    private string GetTimeTTxt(string tStr, string dStr)
    {
        string result = string.Empty;
        int iDDefault = 1;
        int iT = GetTNum(tStr);
        int iD = GetDNum(dStr);

        for (int i = 1; i <= 12; i++)
        {
            if (iT > 10)
                iT = 1;

            if (iDDefault == iD)
                break;
            iT++;
            iDDefault++;
        }

        result = GetT(iT.ToString());

        return result;
    }

    private string GetT(string tStr)
    {
        string result = string.Empty;
        switch (tStr)
        {
            case "1":
                result = "甲";
                break;
            case "2":
                result = "乙";
                break;
            case "3":
                result = "丙";
                break;
            case "4":
                result = "丁";
                break;
            case "5":
                result = "戊";
                break;
            case "6":
                result = "己";
                break;
            case "7":
                result = "庚";
                break;
            case "8":
                result = "辛";
                break;
            case "9":
                result = "壬";
                break;
            case "10":
                result = "癸";
                break;
            case "0":
                result = "癸";
                break;
        }

        return result;
    }

    private int GetTNum(string tStr)
    {
        int result = 0;
        switch (tStr)
        {
            case "甲":
                result = 1;
                break;
            case "乙":
                result = 2;
                break;
            case "丙":
                result = 3;
                break;
            case "丁":
                result = 4;
                break;
            case "戊":
                result = 5;
                break;
            case "己":
                result = 6;
                break;
            case "庚":
                result = 7;
                break;
            case "辛":
                result = 8;
                break;
            case "壬":
                result = 9;
                break;
            case "癸":
                result = 10;
                break;
        }

        return result;
    }

    private string GetD(string dStr)
    {
        string result = string.Empty;
        switch (dStr)
        {
            case "1":
                result = "子";
                break;
            case "2":
                result = "丑";
                break;
            case "3":
                result = "寅";
                break;
            case "4":
                result = "卯";
                break;
            case "5":
                result = "辰";
                break;
            case "6":
                result = "巳";
                break;
            case "7":
                result = "午";
                break;
            case "8":
                result = "未";
                break;
            case "9":
                result = "申";
                break;
            case "10":
                result = "酉";
                break;
            case "11":
                result = "戌";
                break;
            case "12":
                result = "亥";
                break;
            case "0":
                result = "亥";
                break;
        }

        return result;
    }

    private int GetDNum(string dStr)
    {
        int result = 0;
        switch (dStr)
        {
            case "子":
                result = 1;
                break;
            case "丑":
                result = 2;
                break;
            case "寅":
                result = 3;
                break;
            case "卯":
                result = 4;
                break;
            case "辰":
                result = 5;
                break;
            case "巳":
                result = 6;
                break;
            case "午":
                result = 7;
                break;
            case "未":
                result = 8;
                break;
            case "申":
                result = 9;
                break;
            case "酉":
                result = 10;
                break;
            case "戌":
                result = 11;
                break;
            case "亥":
                result = 12;
                break;
        }

        return result;
    }

    #endregion

    #region Get Dayun

    private bool CheckOddNumber(int num)
    {
        return (num % 2 == 1);
    }

    private void GetTex(int i1, int i2, bool IsBack, ControlCollection ctls)
    {
        int lblCount = 0;
        List<Label> lblList = new List<Label>();

        foreach (Control c in ctls)
        {
            if (c is Label)
            {
                var item = c as Label;
                if (item.ID.Contains("LabelB"))
                {
                    lblList.Add(item);
                }
            }

            if (c.HasControls())
            {
                GetTex(i1, i2, IsBack, c.Controls);
            }
        }

        lblList = lblList.OrderBy(p => int.Parse(p.ID.Substring(6, (p.ID.Length - 6)))).ToList();

        foreach (var lbl in lblList)
        {
            lblCount++;

            if (!IsBack)
            {
                if (CheckOddNumber(lblCount))
                {
                    if (i1 < 10)
                        i1++;
                    else
                        i1 = 1;
                }
                else
                {
                    if (i2 < 12)
                        i2++;
                    else
                        i2 = 1;
                }
            }
            else
            {
                if (CheckOddNumber(lblCount))
                {
                    if (i1 > 1)
                        i1--;
                    else
                        i1 = 10;
                }
                else
                {
                    if (i2 > 1)
                        i2--;
                    else
                        i2 = 12;
                }
            }

            if (CheckOddNumber(lblCount))
            {
                lbl.Text = GetT(i1.ToString());
            }
            else
            {
                lbl.Text = GetD(i2.ToString());
            }
        }
    }

    private void GetN(string year, string month, string day, bool IsBack)
    {
        DateTime dt1 = new DateTime(), dt2 = new DateTime();
        DateTime cDate = Convert.ToDateTime(year + "/" + month + "/" + day);

        if (Convert.ToDateTime(year + "/2/4 00:00") <= cDate && cDate < Convert.ToDateTime(year + "/3/6 00:00"))
        {
            GetDT12(Convert.ToDateTime(year + "/2/4 00:00"), Convert.ToDateTime(year + "/3/6 00:00"), cDate, IsBack, ref dt1, ref dt2);
        }
        else if (Convert.ToDateTime(year + "/3/6 00:00") <= cDate && cDate < Convert.ToDateTime(year + "/4/5 00:00"))
        {
            GetDT12(Convert.ToDateTime(year + "/3/6 00:00"), Convert.ToDateTime(year + "/4/5 00:00"), cDate, IsBack, ref dt1, ref dt2);
        }
        else if (Convert.ToDateTime(year + "/4/5 00:00") <= cDate && cDate < Convert.ToDateTime(year + "/5/6 00:00"))
        {
            GetDT12(Convert.ToDateTime(year + "4/5 00:00"), Convert.ToDateTime(year + "/5/6 00:00"), cDate, IsBack, ref dt1, ref dt2);
        }
        else if (Convert.ToDateTime(year + "/5/6 00:00") <= cDate && cDate < Convert.ToDateTime(year + "/6/6 00:00"))
        {
            GetDT12(Convert.ToDateTime(year + "/5/6 00:00"), Convert.ToDateTime(year + "/6/6 00:00"), cDate, IsBack, ref dt1, ref dt2);
        }
        else if (Convert.ToDateTime(year + "/6/6 00:00") <= cDate && cDate < Convert.ToDateTime(year + "/7/7 00:00"))
        {
            GetDT12(Convert.ToDateTime(year + "/6/6 00:00"), Convert.ToDateTime(year + "/7/7 00:00"), cDate, IsBack, ref dt1, ref dt2);
        }
        else if (Convert.ToDateTime(year + "/7/7 00:00") <= cDate && cDate < Convert.ToDateTime(year + "/8/8 00:00"))
        {
            GetDT12(Convert.ToDateTime(year + "/7/7 00:00"), Convert.ToDateTime(year + "/7/7 00:00"), cDate, IsBack, ref dt1, ref dt2);
        }
        else if (Convert.ToDateTime(year + "/8/8 00:00") <= cDate && cDate < Convert.ToDateTime(year + "/9/8 00:00"))
        {
            GetDT12(Convert.ToDateTime(year + "/8/8 00:00"), Convert.ToDateTime(year + "/9/8 00:00"), cDate, IsBack, ref dt1, ref dt2);
        }
        else if (Convert.ToDateTime(year + "/9/8 00:00") <= cDate && cDate < Convert.ToDateTime(year + "/10/8 00:00"))
        {
            GetDT12(Convert.ToDateTime(year + "/9/8 00:00"), Convert.ToDateTime(year + "/10/8 00:00"), cDate, IsBack, ref dt1, ref dt2);
        }
        else if (Convert.ToDateTime(year + "/10/8 00:00") <= cDate && cDate < Convert.ToDateTime(year + "/11/8 00:00"))
        {
            GetDT12(Convert.ToDateTime(year + "/10/8 00:00"), Convert.ToDateTime(year + "/11/8 00:00"), cDate, IsBack, ref dt1, ref dt2);
        }
        else if (Convert.ToDateTime(year + "/11/8 00:00") <= cDate && cDate < Convert.ToDateTime(year + "/12/7 00:00"))
        {
            GetDT12(Convert.ToDateTime(year + "/11/8 00:00"), Convert.ToDateTime(year + "/12/7 00:00"), cDate, IsBack, ref dt1, ref dt2);
        }
        else if (Convert.ToDateTime(year + "/12/7 00:00").AddYears(-1) <= cDate && cDate < Convert.ToDateTime(year + "/1/6 00:00"))
        {
            GetDT12(Convert.ToDateTime(year + "/12/7 00:00").AddYears(-1), Convert.ToDateTime(year + "/1/6 00:00"), cDate, IsBack, ref dt1, ref dt2);
            
        }
        else if (Convert.ToDateTime(year + "/1/6 00:00") <= cDate && cDate < Convert.ToDateTime(year + "/2/4 00:00"))
        {
            GetDT12(Convert.ToDateTime(year + "/1/6 00:00"), Convert.ToDateTime(year + "/2/4 00:00"), cDate, IsBack, ref dt1, ref dt2);
        }

        TimeSpan ts = dt2 - dt1;
        int iN = Convert.ToInt32(Math.Floor((Math.Floor(ts.TotalDays) / 3))) + 1;
        GetNText(iN, this.Page.Controls);
    }

    private void GetDT12(DateTime startDt, DateTime endDt, DateTime cDate, bool IsBack, ref DateTime dt1, ref DateTime dt2)
    {
        if (IsBack)
        {
            dt2 = cDate;
            dt1 = startDt;
        }
        else
        {
            dt2 = endDt;
            dt1 = cDate;
        }
    }

    private void GetNText(int iN, ControlCollection ctls)
    {
        int lblCount = iN;
        List<Label> lblList = new List<Label>();

        foreach (Control c in ctls)
        {
            if (c is Label)
            {
                var item = c as Label;
                if (item.ID.Contains("LabelN"))
                {
                    lblList.Add(item);
                }
            }

            if (c.HasControls())
            {
                GetNText(iN, c.Controls);
            }
        }

        lblList = lblList.OrderBy(p => int.Parse(p.ID.Substring(6, (p.ID.Length - 6)))).ToList();

        foreach (var lbl in lblList)
        {
            lbl.Text = lblCount.ToString() + "歲";
            lblCount = lblCount + 10;
        }
    }

    #endregion

    #endregion
}